# import-service

A TypeScript utility library for building streaming data-import pipelines. It provides reusable contracts and implementations for reading records, transforming CSV or fixed-width data, validating records, writing results, reporting errors, and working with import-related files and dates.

The library is designed to keep source-specific parsing and destination-specific writing outside the import orchestration. An application supplies an asynchronous iterable, a transformer, a writer, and the handlers it needs; `ImportService` or `Importer` coordinates the record-by-record workflow.

> **Scope of this README**  
> This document describes the source code supplied for analysis. It does not assume package entry points, package scripts, external CSV tokenization libraries, database drivers, or behavior from dependencies that are not shown in that source.

## Table of contents

- [What the library provides](#what-the-library-provides)
- [Import pipeline](#import-pipeline)
- [Core contracts and types](#core-contracts-and-types)
- [Importer APIs](#importer-apis)
- [CSV transformation](#csv-transformation)
- [Fixed-width transformation](#fixed-width-transformation)
- [Error and exception handlers](#error-and-exception-handlers)
- [File and stream utilities](#file-and-stream-utilities)
- [Date, value, and collection utilities](#date-value-and-collection-utilities)
- [Usage example](#usage-example)
- [Behavioral details and edge cases](#behavioral-details-and-edge-cases)
- [Guidance for extending the library](#guidance-for-extending-the-library)
- [API inventory](#api-inventory)

## What the library provides

The source code contains five related groups of functionality:

1. **Import orchestration** — `ImportService<T, S>` and `Importer<T, S>` consume an `AsyncIterable<S>`, optionally skip initial items, transform each remaining item, optionally validate it, write valid records, report failures, periodically log progress, and flush the writer after normal completion.
2. **Record transformation** — `CSVTransformer<T>` / `CSVParser<T>` map positional string fields to object properties using an `Attributes` definition. `FixedLengthTransformer<T>` / `FixedLengthParser<T>` do the same for fixed-width text records.
3. **Validation and diagnostics contracts** — interfaces for validators, writers, error handlers, and exception handlers, plus default `ErrorHandler<T>` and `ExceptionHandler<S>` implementations.
4. **File and stream helpers** — asynchronous line reading, append-oriented write streams, log writing, directory creation, and filename filtering helpers.
5. **Value and date helpers** — parsers, nullable-field handling, filename date extraction, date/time formatting, and field selection based on metadata.

The library does **not** contain a CSV lexical parser in the supplied source. `CSVTransformer` expects an already-tokenized `string[]`; handling delimiters, quoted values, escaped quotes, and embedded newlines must happen before records reach it.

## Import pipeline

Both importer classes implement the same basic sequential pipeline:

```mermaid
flowchart TD
    A[AsyncIterable input] --> B{Input index is below skip?}
    B -- Yes --> C[Ignore input item]
    B -- No --> D[Transform input to T]
    D --> E{Validator configured?}
    E -- No --> G[Writer.write]
    E -- Yes --> F[Validate transformed record]
    F --> H{Validation errors?}
    H -- Yes --> I[Error handler, when configured]
    H -- No --> G
    G --> J{Writer result greater than zero?}
    J -- Yes --> K[Increment success]
    J -- No --> L[Do not increment success]
    I --> M[Continue with next input]
    K --> M
    L --> M
    D -. thrown exception .-> N[Exception handler]
    F -. thrown exception .-> N
    G -. thrown exception .-> N
    N --> M
    M --> O{More input?}
    O -- Yes --> B
    O -- No --> P[Writer flush, when available]
    P --> Q[Return Result]
```

Important characteristics:

- The input is consumed with `for await ... of`, so it can be a stream-backed or otherwise asynchronous iterable.
- Each item is processed with `await` before the next item is read. The implementation is sequential; it does not introduce concurrent transformation or writes.
- `skip` counts input items, not successful records. For a file whose first item is a header, pass `skip = 1` when the iterable yields one item per row.
- Validation is optional. When no validator is supplied, the transformed record is written directly.
- Validation failures are reported through the error handler, if supplied, and are not written.
- Transformation, validation, and write exceptions are passed to the exception handler. The importer then counts that item as unsuccessful and continues, assuming the handler itself does not throw.
- A write counts as one successful record only when `write()` returns a number greater than zero. The numeric value returned by the writer is not added to `success`.
- `total` counts every input item processed after `skip`, including invalid records and records that fail during transformation or writing.
- The optional writer `flush()` is called once after the iterable completes normally, even when there were no eligible records. The implementation does not use `finally`, so a failure in iteration or an exception handler can prevent the flush.

The result has this shape:

```ts
export interface Result {
  total: number
  success: number
}
```

`total` is the number of attempted input records after skipping. `success` is the number of records whose writer returned a value greater than zero. The number of failed or rejected records can be derived as `total - success` when the import completes and returns a result.

## Core contracts and types

### `SimpleMap`

```ts
export interface SimpleMap {
  [key: string]: string | number | boolean | Date
}
```

Used for structured logging metadata.

### `DataType`

The supported metadata type names are:

```ts
export type DataType =
  | "ObjectId"
  | "date" | "datetime" | "time"
  | "boolean" | "number" | "integer" | "string" | "text"
  | "object" | "array" | "binary"
  | "primitives" | "booleans" | "numbers" | "integers" | "strings"
  | "dates" | "datetimes" | "times"
```

The CSV and fixed-width field-parser factories actively convert only `number`, `integer`, `date`, `datetime`, and `boolean`. Other types are assigned as strings by the default field parser. The presence of a value in the `DataType` union does not by itself imply special parsing behavior.

### `Attribute` and `Attributes`

```ts
export interface Attribute {
  type?: DataType
  required?: boolean
  default?: string | number | Date | boolean
  length?: number
}

export interface Attributes {
  [key: string]: Attribute
}
```

`Attributes` provides field metadata. Its property order is significant for positional CSV and fixed-width parsing:

- For CSV, the first metadata key maps to `data[0]`, the second to `data[1]`, and so on.
- For fixed-width data, the first key describes the first segment, the second key the next segment, and so on.

The CSV parsers use the `type` property to select a converter. The fixed-width parsers use both `length` and `type`. The `required` and `default` properties are not applied automatically by these transformer classes; `required` is used by `handleNullable()`.

The fixed-width variant requires a length on every field:

```ts
export interface FixedLengthAttribute extends Attribute {
  length: number
}

export interface FixedLengthAttributes {
  [key: string]: FixedLengthAttribute
}
```

### Error and processing contracts

```ts
export interface ErrorMessage {
  field: string
  code: string
  param?: string | number | Date
  message?: string
}

export interface Parser<T, S> {
  parse: (data: S) => Promise<T>
}

export interface Transformer<T, S> {
  transform: (data: S) => Promise<T>
}

export interface Validator<T> {
  validate: (data: T) => Promise<ErrorMessage[]>
}

export interface Writer<T> {
  write: (obj: T) => Promise<number>
  flush?: () => Promise<number>
}

export interface ErrHandler<T> {
  handleError(rs: T, errors: ErrorMessage[], i?: number, filename?: string): void
}

export interface ExHandler<S> {
  handleException(res: S, err: any, i?: number, filename?: string): void
}
```

`Parser<T, S>` and `Transformer<T, S>` have parallel shapes but different method names. The import orchestration classes use a transformer contract.

## Importer APIs

The code exposes two import orchestration classes. They share the same processing algorithm but receive dependencies in different forms.

### `ImportService<T, S>` — interface-based API

Constructor parameters, in order:

```ts
new ImportService<T, S>(
  skip: number,
  filename: string,
  read: AsyncIterable<S>,
  transformer: Transformer<T, S>,
  writer: Writer<T>,
  exceptionHandler: ExHandler<S>,
  logInfo: (msg: string, m?: SimpleMap) => void,
  progressSize: number = 10000,
  validator?: Validator<T>,
  errorHandler?: ErrHandler<T>,
)
```

This API accepts objects implementing the library's `Transformer`, `Writer`, `ExHandler`, `Validator`, and `ErrHandler` contracts. `exceptionHandler` and `logInfo` are required constructor dependencies in the shown implementation. The validator and error handler are optional.

Use `ImportService` when application components already expose the named interface methods (`transform`, `write`, `handleException`, `validate`, and `handleError`).

### `Importer<T, S>` — callback-based API

Constructor parameters, in order:

```ts
new Importer<T, S>(
  skip: number,
  filename: string,
  read: AsyncIterable<S>,
  transform: (data: S) => Promise<T>,
  write: (obj: T) => Promise<number>,
  flush?: () => Promise<number>,
  handleException?: (res: S, err: any, i?: number, filename?: string) => void,
  logInfo?: (msg: string, m?: SimpleMap) => void,
  progressSize: number = 10000,
  validate?: (obj: T) => Promise<ErrorMessage[]>,
  handleError?: (res: T, errors: ErrorMessage[], i?: number, filename?: string) => void,
)
```

This API accepts functions directly rather than interface objects. Its exception handler and progress logger are optional. Its writer callback and transform callback are required.

The two classes are functionally similar but are not constructor-compatible. Do not substitute one for the other without adapting the dependencies.

### Progress logging

Both classes default `progressSize` to `10000`. A progress message is emitted after each group of `progressSize` eligible input records:

```text
Progress: <processed-count> records processed of file '<filename>'
```

The progress counter excludes skipped input items. In `ImportService`, a logger is required and invoked at the threshold. In `Importer`, logging occurs only when an optional `logInfo` callback is supplied.

### Record index passed to handlers

The index is the zero-based position of the item in the original iterable, including skipped items. It is not a one-based spreadsheet row number. Applications that need a displayed row number may need to add the header offset or one-based adjustment themselves.

## CSV transformation

### `CSVTransformer<T>` and `CSVParser<T>`

Both classes accept `Attributes` and create an ordered list of field parsers with `createCSVFieldParsers()`.

```ts
const attrs: Attributes = {
  id: { type: "string", required: true },
  quantity: { type: "integer" },
  createdAt: { type: "datetime" },
  active: { type: "boolean" },
}

const transformer = new CSVTransformer<MyRecord>(attrs)
const record = await transformer.transform(["u-1", "12", "2025-01-15", "Y"])
```

The resulting object is populated by position:

| Input position | Attribute key | Type behavior |
|---:|---|---|
| `data[0]` | `id` | Raw string |
| `data[1]` | `quantity` | Number conversion via `parseFloat` |
| `data[2]` | `createdAt` | JavaScript `Date` conversion |
| `data[3]` | `active` | Boolean conversion (`1`, `Y`, `T` are true) |

Behavior:

- The number of fields processed is `Math.min(data.length, fieldParsers.length)`.
- Extra input columns are ignored.
- Missing trailing columns are not assigned to the result object.
- Field names and order come from the `Attributes` object.
- `required`, `default`, and `length` do not cause validation or default-value assignment in these classes.
- `CSVParser<T>` exposes `parse()`; `CSVTransformer<T>` exposes `transform()`. Their mapping logic is otherwise the same in the supplied source.

### Field parser customization

`ICSVFieldParser<T>` describes a parser with a `name` and a synchronous `parse(data, key, value)` method. `CSVFieldParser<T>` is the default string parser. `createCSVFieldParsers<T>(attrs)` creates one parser per attribute in enumeration order and replaces its `parse` function for supported data types.

A custom parser can follow the same interface. The supplied transformer creates its parser list internally, so customization beyond the provided factory behavior may require extending or composing the transformer in application code.

## Fixed-width transformation

### `FixedLengthTransformer<T>` and `FixedLengthParser<T>`

These classes use `FixedLengthAttributes` to split a text record into sequential fixed-size segments.

```ts
const attrs: FixedLengthAttributes = {
  id: { type: "string", length: 10 },
  amount: { type: "number", length: 8 },
  active: { type: "boolean", length: 1 },
}

const transformer = new FixedLengthTransformer<MyRecord>(attrs)
const record = await transformer.transform("U-100     0012.50Y")
```

For each field, the implementation:

1. Reads `length` characters using `substring()`.
2. Advances the offset by that field length.
3. Trims the segment with `trim()`.
4. Applies the parser selected by `type`.

The field order in the attributes object determines the record layout. Extra characters after the final configured field are ignored. When the source line is shorter than the configured total length, `substring()` returns the available suffix; no explicit length error is raised by the transformer.

`FixedLengthParser<T>` exposes `parse()` and `FixedLengthTransformer<T>` exposes `transform()`. Their field-splitting behavior is otherwise equivalent.

`IFixedLengthFieldParser<T>`, `FixedLengthFieldParser<T>`, and `createFixedLengthFieldParsers<T>()` provide the corresponding field-level abstraction and factory.

## Error and exception handlers

### `ErrorHandler<T>`

Handles validation errors reported by a `Validator<T>`. Its method signature is:

```ts
handleError(
  rs: T,
  err: ErrorMessage[],
  i?: number,
  filename?: string,
): void
```

Constructor:

```ts
new ErrorHandler<T>(
  logError: (obj: string, m?: SimpleMap) => void,
  filename?: string,
  lineNumber?: string,
  mp?: SimpleMap,
  prefix?: string,
)
```

- Default prefix: `Message is invalid: `.
- `filename` and `lineNumber` constructor arguments are metadata property names, not actual filename or line values.
- When a metadata key name is configured, the corresponding runtime value is added to a cloned copy of `mp` and supplied as the logger's second argument.
- When a metadata key is not configured, the relevant filename or line number is included in the log message text instead.
- The record and validation errors are formatted using `toString()`.

### `ExceptionHandler<S>`

Handles exceptions thrown while transforming, validating, or writing a record:

```ts
handleException(
  rs: S,
  err: any,
  i?: number,
  filename?: string,
): void
```

Constructor parameters have the same structure as `ErrorHandler<T>`:

```ts
new ExceptionHandler<S>(
  logError: (obj: string, m?: SimpleMap) => void,
  filename?: string,
  lineNumber?: string,
  mp?: SimpleMap,
  prefix?: string,
)
```

- Default prefix: `Error to write: `.
- It logs the original input item `S`, not the transformed record `T`.
- Filename and line-number metadata are handled in the same general way as `ErrorHandler<T>`.

The names `ErrorHandler` and `ExceptionHandler` reflect separate paths: validation returning one or more `ErrorMessage` objects is an error-handler event; a thrown exception is an exception-handler event.

## File and stream utilities

### Reading lines

```ts
const lines: AsyncIterable<string> = await createReader(filename, "utf-8")
```

`createReader(filename, opts?)`:

- Creates an `fs.createReadStream()`.
- Defaults the encoding to `utf-8`.
- Waits for the stream's `open` event.
- Wraps it in `readline.createInterface()` with `crlfDelay: Infinity`.
- Returns the readline interface as an `AsyncIterable<string>`.

It reads text lines; it does not split CSV columns.

### Writing log files

```ts
const writer = createLogWriter("./logs", "import.log")
writer.write("Import started")
writer.end()
```

Related APIs:

- `options` — default stream options `{ flags: "a", encoding: "utf-8" }`.
- `createWriteStream(dir, filename, opts?)` — creates the directory recursively and opens a write stream at `path.join(dir, filename)`. The default flags append to an existing file.
- `createLogWriter(dir, filename, opts?, suffix?)` — creates a `LogWriter` around the stream.
- `LogWriter.write(data)` — writes `data + suffix`; the default suffix is a newline. Returns the boolean returned by Node's stream `write()` call.
- `LogWriter.end(cb?)` — ends the underlying stream.
- `mkdirSync(dir)` — creates a directory recursively when it does not already exist.

`LogWriter.write()` does not wait for the stream's `drain` event. Callers that need explicit backpressure management must handle it at the stream level.

### Filename and collection helpers

- `buildStrings(files: String[])` — converts each value to a primitive string with `.toString()`.
- `getFiles(files, check)` — returns the file names for which `check(file)` returns exactly `true`.
- `NameChecker(prefix, suffix).check(name)` — checks `startsWith(prefix)` and `endsWith(suffix)`.

## Date, value, and collection utilities

### Parsing helpers

| Function | Behavior |
|---|---|
| `parseNum(s?)` | Returns `undefined` for missing/empty or non-numeric input; otherwise returns `parseFloat(s)`. |
| `parseNumber(s, d)` | Returns the default `d` for missing/empty or non-numeric input; otherwise returns `parseFloat(s)`. |
| `parseDate(s, undefinedIfInvalid?)` | Returns `undefined` for missing/empty input. For valid input, returns a `Date`. For invalid input, returns `undefined` only when `undefinedIfInvalid` is truthy; otherwise it returns an invalid `Date` object. |
| `toString(v)` | Returns a string unchanged; otherwise returns `JSON.stringify(v)`. |

`parseNum()` and `parseNumber()` use `parseFloat()`, so strings such as `"12.5xyz"` are accepted as `12.5`. They are not strict whole-string numeric validators.

### CSV/fixed-width conversion functions in `resources`

`resources` is an exported class containing static field converters:

- `resources.parseNumber(res, key, v)` — when `v` is truthy and global `isNaN(v)` is false, assigns `parseFloat(v)` to `res[key]`.
- `resources.parseDate(res, key, v)` — constructs a `Date` and assigns it only when its timestamp is valid.
- `resources.parseBool(res, key, v)` — if `v` is non-empty, assigns `true` only for the exact values `"1"`, `"Y"`, or `"T"`; every other non-empty value becomes `false`.
- `resources.regex` — regular expression used by `getDate()` to locate the filename date/time segment.

The boolean conversion is case-sensitive. For example, `"Y"` is true, while `"y"`, `"true"`, `"yes"`, `"N"`, and `"0"` are false.

### Nullable values

```ts
handleNullable(obj, attrs)
```

Mutates `obj` and returns it. It examines the object's existing keys. If a value is exactly the empty string (`""`) and the matching attribute exists with `required` falsy, it replaces that value with `null`.

It does not:

- create missing object properties;
- apply `default` values;
- convert whitespace-only strings;
- reject empty values for required fields;
- inspect fields not already present on the object.

### Metadata helpers

- `getFields(attrs, type)` — returns attribute names whose `type` exactly equals the requested type.
- `reformatDates(obj, ignores)` — mutates an object, converting valid `Date` values to the custom `toISOString()` string unless the field name is in `ignores`.

### Date and filename helpers

- `getDate(fileName)` — uses `resources.regex` to extract a 14-digit date/time segment from a CSV filename and converts it to a `Date`; returns `undefined` when no match or a valid date cannot be produced. The constructed date-time string has no explicit timezone, so JavaScript interprets it using the runtime's local-time rules.
- `getPrefix(s, date, offset?, separator?)` — concatenates `s` with a formatted date; if `offset` is supplied, it first adds that many calendar days.
- `dateToString(date, separator?)` — formats local year, month, and day as `YYYYMMDD`, inserting `separator` between components when provided.
- `timeToString(date, separator?)` — formats local hours, minutes, and seconds as `HHMMSS`, inserting `separator` when provided.
- `pad2(n)` — pads values below 10 with a leading zero.
- `addDays(date, days)` — returns a new `Date` adjusted by calendar days using local date operations.
- `toISOString(date)` — builds a timestamp from the library's local date/time formatters, milliseconds, and `getTimezone()`; it is a custom formatter, not a call to the native `Date.toISOString()`.
- `getTimezone(date)`, `getMinutes(value)`, and `getMilliseconds(date)` — support the custom timestamp formatter.

**Date-formatting caution:** `getTimezone()` as supplied does not correctly handle all timezone offsets. Its current branches format offsets as whole hours and do not correctly preserve non-zero offset minutes (for example, a half-hour or quarter-hour timezone). It should be covered by tests before relying on `toISOString()` for cross-timezone interchange. Prefer the native `Date.toISOString()` when a UTC ISO timestamp is required and when changing behavior is acceptable.

## Usage example

The following example demonstrates the interface-based importer. The `readRows`, `writer`, `validator`, and handlers are application-provided implementations; `readRows` must yield arrays of already-tokenized CSV fields.

```ts
import {
  Attributes,
  CSVTransformer,
  ErrorHandler,
  ExceptionHandler,
  ImportService,
  Validator,
  Writer,
} from "import-service"

interface UserRecord {
  id: string
  username: string
  email: string
  phone?: string
  status?: boolean
  createdDate?: Date
}

const attributes: Attributes = {
  // Attribute order must match the incoming CSV column order.
  id: { type: "string", required: true },
  username: { type: "string", required: true },
  email: { type: "string", required: true },
  phone: { type: "string" },
  status: { type: "boolean" },
  createdDate: { type: "datetime" },
}

const transformer = new CSVTransformer<UserRecord>(attributes)

const validator: Validator<UserRecord> = {
  async validate(record) {
    const errors = []
    if (!record.id) {
      errors.push({ field: "id", code: "REQUIRED", message: "id is required" })
    }
    if (!record.email) {
      errors.push({ field: "email", code: "REQUIRED", message: "email is required" })
    }
    return errors
  },
}

const writer: Writer<UserRecord> = {
  async write(record) {
    // Return a positive number when this record was written successfully.
    return await saveUser(record)
  },
  async flush() {
    // Flush any application-managed batch, if applicable.
    return 0
  },
}

const logError = (message: string, metadata?: Record<string, any>) => {
  console.error(message, metadata)
}

const exceptionHandler = new ExceptionHandler<string[]>(logError, "filename", "lineNumber")
const errorHandler = new ErrorHandler<UserRecord>(logError, "filename", "lineNumber")

// An application CSV reader/parser provides this AsyncIterable<string[]>.
const readRows: AsyncIterable<string[]> = getParsedCsvRows()

const importer = new ImportService<UserRecord, string[]>(
  1, // skip the header row
  "users.csv",
  readRows,
  { transform: (row) => transformer.transform(row) },
  writer,
  exceptionHandler,
  (message) => console.info(message),
  10000,
  validator,
  errorHandler,
)

const result = await importer.import()
console.info(`Imported ${result.success} of ${result.total} records`)
```

The import path in the example (`"import-service"`) is illustrative. Use the package's actual configured entry point and exported symbols in the consuming project. The supplied source does not include package metadata showing its published module path.

## Behavioral details and edge cases

These details are important when extending or depending on the library:

1. **Sequential execution.** Each input item is transformed, validated, and written before the next item is consumed. This gives straightforward ordering and avoids an internal concurrency limit/configuration concern, but it does not maximize parallel throughput.
2. **`success` counts records, not affected rows.** A writer result of `5` increments `success` by one, not five. A result of `0` or a negative value does not increment it.
3. **CSV mapping is positional.** Attribute declaration/enumeration order must match the upstream column order. There is no header-name lookup in the shown parser.
4. **The CSV transformer is not a CSV tokenizer.** It receives `string[]`; `createReader()` yields raw lines. An application needs a separate row parser between those components when processing actual CSV text.
5. **Type conversion is deliberately small.** `integer` uses `parseFloat()` and does not enforce integer values. The boolean parser recognizes only exact `1`, `Y`, and `T` as true.
6. **Metadata defaults are not applied by transformers.** `Attribute.default` and `Attribute.required` are not automatically enforced by `CSVTransformer` or `FixedLengthTransformer`.
7. **Fixed-width parsing trims each field.** Leading and trailing whitespace in each segment is removed before type conversion. This may be unsuitable for fields where spaces are significant.
8. **Short and long records are not rejected by the transformers.** CSV extra columns are ignored and missing columns are omitted. Fixed-width extra characters are ignored and short segments are accepted as returned by `substring()`.
9. **Handlers should not throw.** Exceptions are caught around transform/validate/write, then sent to the exception handler. If the handler throws, the import operation can reject and stop.
10. **Flush is on normal completion.** There is no `finally` block around iterable processing. Do not assume `flush()` runs after a source, writer, or handler failure.
11. **`parseDate()` can return an invalid `Date`.** Pass `true` for `undefinedIfInvalid` when invalid input should become `undefined`.
12. **Custom timezone formatting needs tests.** `getTimezone()` does not preserve fractional-hour offsets correctly; do not assume `toISOString()` is equivalent to native UTC ISO formatting.
13. **The date parser is runtime-dependent.** `new Date(string)` parsing can vary with input format and runtime conventions. Use explicit input formats where deterministic parsing is required.
14. **The filename date parser rejects timestamp zero.** `getDate()` checks `if (!num || isNaN(num))`; a parsed timestamp whose millisecond value is zero is treated as invalid.
15. **Empty/null handling is narrow.** `handleNullable()` converts only existing properties with exact empty-string values and non-required attributes.

## Guidance for extending the library

This section is written for maintainers and AI coding agents implementing additional features in the style of this library.

### Preserve the existing separation of responsibilities

- Keep import orchestration generic over `T` (the transformed record) and `S` (the source item).
- Keep source-format parsing in parser/transformer classes.
- Keep destination persistence behind the `Writer<T>` contract or the callback equivalent used by `Importer<T, S>`.
- Keep validation behind `Validator<T>` or the callback equivalent.
- Keep validation failures separate from thrown exceptions: return `ErrorMessage[]` for expected data errors; throw for exceptional processing failures.
- Keep logging side effects in injected handlers/callbacks rather than coupling the core importer to a particular logger or database.

### Follow the established TypeScript style

- Use generic type parameters to keep source (`S`) and target (`T`) data shapes distinct.
- Prefer small interfaces for injected behavior (`Transformer`, `Validator`, `Writer`, `ErrHandler`, `ExHandler`).
- Use `async` methods and `Promise` return types for asynchronous contracts.
- Use `AsyncIterable<S>` for streaming input rather than requiring the entire source to be loaded into memory.
- Preserve the existing method naming: `transform`, `parse`, `validate`, `write`, `flush`, `handleError`, and `handleException`.
- Preserve the simple object-based metadata model (`Attributes`) for field definitions.
- Bind instance methods in constructors where the existing classes do so and methods may be passed as callbacks.

### When adding a new source format

1. Define the input shape `S` and the output record shape `T`.
2. Add a parser/transformer contract or implementation that converts one source item into one `T`.
3. Keep field ordering and conversion rules explicit.
4. Reuse the `Transformer<T, S>` contract so the result can be passed to `ImportService<T, S>`.
5. Add tests for missing, extra, malformed, and boundary fields, plus type conversion behavior.

### When adding a new destination

1. Implement `Writer<T>` with `write(obj): Promise<number>`.
2. Return a positive number only when the record should count as successful under the importer's current rule.
3. Implement `flush()` when the destination batches or buffers writes.
4. Ensure application code flushes or closes any underlying resources according to that destination's lifecycle.
5. Test partial failures and the writer's return-value semantics.

### When changing import orchestration

Preserve or deliberately revise the following contract points, and update tests and this README together:

- input order and sequential processing;
- `skip` counting source items;
- `total` counting attempted items after skip;
- `success` incrementing once for each positive writer result;
- validation failures going to `ErrHandler`;
- thrown failures going to `ExHandler`;
- handler index being zero-based in the original iterable;
- progress logging interval and count;
- writer flush behavior on normal completion and failures.

Do not introduce concurrency, retries, transaction boundaries, dead-letter queues, cancellation, checkpointing, or automatic file discovery as if they were existing capabilities. They are not implemented in the supplied source. Such additions should be explicit API/design changes with tests.

### Minimum tests for new parser behavior

For CSV and fixed-width parsers, test:

- fields in the expected order;
- fewer source fields than attributes;
- more source fields than attributes;
- empty strings and whitespace-only strings;
- valid and invalid numbers;
- decimal values declared as `integer`;
- valid and invalid dates;
- boolean values including `1`, `Y`, `T`, lowercase variants, `0`, and empty input;
- fixed-width short records, long records, and field trimming;
- nullable conversion for required, optional, missing, and unknown attributes.

## API inventory

The following symbols are declared in the supplied source.

### Import orchestration and contracts

- `Importer<T, S>`
- `ImportService<T, S>`
- `Result`
- `Parser<T, S>`
- `Transformer<T, S>`
- `Validator<T>`
- `Writer<T>`
- `ErrHandler<T>`
- `ExHandler<S>`
- `ErrorMessage`
- `SimpleMap`

### Attribute metadata

- `DataType`
- `Attribute`
- `Attributes`
- `FixedLengthAttribute`
- `FixedLengthAttributes`

### CSV parsing and transformation

- `CSVTransformer<T>`
- `CSVParser<T>`
- `ICSVFieldParser<T>`
- `CSVFieldParser<T>`
- `createCSVFieldParsers<T>()`

### Fixed-width parsing and transformation

- `FixedLengthTransformer<T>`
- `FixedLengthParser<T>`
- `IFixedLengthFieldParser<T>`
- `FixedLengthFieldParser<T>`
- `createFixedLengthFieldParsers<T>()`

### Error handling and values

- `ErrorHandler<T>`
- `ExceptionHandler<S>`
- `resources`
- `toString()`
- `handleNullable()`
- `getFields()`
- `reformatDates()`

### Files, streams, and names

- `buildStrings()`
- `getFiles()`
- `NameChecker`
- `mkdirSync()`
- `createReader()`
- `StreamOptions`
- `options`
- `createWriteStream()`
- `createLogWriter()`
- `LogWriter`

### Date and number utilities

- `getDate()`
- `getPrefix()`
- `pad2()`
- `dateToString()`
- `timeToString()`
- `toISOString()`
- `getTimezone()`
- `getMinutes()`
- `getMilliseconds()`
- `addDays()`
- `parseNum()`
- `parseNumber()`
- `parseDate()`

---

## Source-derived notes for maintainers

- `CSVParser<T>` and `CSVTransformer<T>` duplicate the same mapping algorithm, with `parse()` versus `transform()` as the public method difference.
- `FixedLengthParser<T>` and `FixedLengthTransformer<T>` likewise duplicate the same splitting algorithm.
- `Importer<T, S>` and `ImportService<T, S>` duplicate the orchestration algorithm but expose callback-based and interface-based dependency injection, respectively.
- The import classes bind their public `import()` method and their private processing methods in their constructors.
- `createReader()` waits for the stream `open` event before returning the readline async iterable.
- The source imports Node.js `events`, `fs`, `node:fs/promises`, `path`, and `readline` APIs. The supplied source does not show the package manifest or TypeScript compiler configuration.

---

## Ecosystem Integration

This sample demonstrates how several [**core-ts**](https://github.com/core-ts) libraries work together.

| Library                                                            | Purpose                             |
|--------------------------------------------------------------------|-------------------------------------|
| [`config-plus`](https://www.npmjs.com/package/config-plus)         | Configuration management            |
| [`logger-core`](https://www.npmjs.com/package/logger-core)         | Structured logging                  |
| [`validation-core`](https://www.npmjs.com/package/validation-core) | High-performance validation library |
| [`import-service`](https://www.npmjs.com/package/import-service)   | Streaming import framework          |
| [`sql-core`](https://www.npmjs.com/package/sql-core)               | SQL abstraction                     |
| [`mysql2-core`](https://www.npmjs.com/package/mysql2-core)         | MySQL implementation                |
| [`postgres-kit`](https://www.npmjs.com/package/postgres-kit)       | PostgreSQL implementation           |
| [`mongodb-kit`](https://www.npmjs.com/package/mongodb-kit)         | Generic MongoDB repositories        |

Each library focuses on a single responsibility.

That demonstrates the intended layering very well.

---

## License

MIT License.

# import-service

> A high-performance, streaming data import framework for Node.js and TypeScript.

`import-service` is a lightweight and extensible framework for building enterprise-grade data import applications. It provides a modular pipeline for reading, transforming, validating, and writing data while maintaining constant memory usage through asynchronous streaming.

```text
  Reader
     │
     ▼
Transformer
     │
     ▼
 Validator (optional)
     │
     ▼
   Writer
     │
     ▼
 Destination
```

Unlike traditional CSV parsers, **import-service is not limited to a specific file format**. It is designed as a general-purpose import framework that supports CSV, fixed-length files, and any custom data source that can be exposed as an `AsyncIterable`.

The framework separates each stage of the import process into independent components, allowing developers to customize every part of the pipeline without modifying the framework itself.

## Detailed Flow
![Import flow with data validation](https://cdn-images-1.medium.com/max/800/1*RK_Wzee40zyMBPKogtat7Q.png)

### Examples:
- [import-sample](https://github.com/typescript-sample/import-sample): import a fix-length file to MySql.
- [import-csv-sample](https://github.com/typescript-sample/import-csv-sample): import a CSV file to MySql.

---

# Why import-service?

Most Node.js import libraries focus on parsing a particular file format.

For example:

```
CSV File
    │
    ▼
CSV Parser
    │
    ▼
 Objects
```

However, real-world enterprise import applications involve much more than parsing.

Typical import workflows include:

* Reading large files
* Converting raw values into domain objects
* Validating business rules
* Writing to destination
  * Writing to databases
  * Calling REST APIs
* Recording rejected records
* Logging import progress
* Handling unexpected exceptions
* Processing millions of records efficiently

`import-service` provides a complete framework for building these workflows.

---

# Features

## Streaming Processing

Process files using `AsyncIterable` without loading the entire file into memory.

* Constant memory usage
* Suitable for very large files
* Supports millions of records

---

## Generic Import Pipeline

The framework separates importing into independent stages.

```
 Reader
    │
    ▼
Transformer
    │
    ▼
Validator (Optional)
    │
    ▼
  Writer
```

Each stage can be replaced independently.

---

## Multiple File Formats

Built-in support for:

* CSV
* Fixed-Length Files

The architecture also allows custom formats such as:

* JSON
* XML
* Excel
* Avro
* Parquet
* Custom text formats

---

## Automatic Type Conversion

Convert raw string values into strongly typed objects.

Supported types include:

* string
* number
* integer
* boolean
* date
* datetime

---

## Validation Pipeline

Validation is completely optional.

When enabled:

```
 Reader
    │
    ▼
Transformer
    │
    ▼
Validator
    │
    ▼
  Writer
```

When disabled:

```
 Reader
    │
    ▼
Transformer
    │
    ▼
 Writer
```

The framework automatically selects the appropriate execution pipeline before processing begins.

---

## Pluggable Components

Every stage can be customized.

* Reader
* Parser
* Transformer
* Validator
* Writer
* Error Handler
* Exception Handler

No component depends on a particular database or file format.

---

## Progress Reporting

Monitor long-running imports.

Example:

```
Importing customers.csv...

Processed 10,000 records...
Processed 20,000 records...
Processed 30,000 records...
```

The reporting interval is configurable.

---

## Enterprise Error Handling

Validation failures and unexpected exceptions are handled independently.

Validation Errors

```
Transformer
     │
     ▼
 Validator
     │
     ▼
Error Handler
```

Runtime Exceptions

```
  Reader
Transformer
  Writer
    │
    ▼
Exception Handler
```

This allows applications to distinguish invalid data from system failures.

---

## Buffered Logging

Built-in buffered logging improves performance during long-running imports while reducing unnecessary disk writes.

---

## TypeScript First

Designed specifically for TypeScript.

* Strong typing
* Generic interfaces
* Async/await
* Modern ES modules

---

## Zero Runtime Dependencies

The framework has no unnecessary runtime dependencies, making it lightweight and easy to integrate into existing applications.

---

# Installation

```bash
npm install import-service
```

---

# Architecture

The framework is built around a modular processing pipeline.

```
   AsyncIterable
         │
         ▼
    Transformer
         │
         ▼
     Validator (Optional)
         │
         ▼
       Writer
         │
         ▼
       Flush
```

Each component has a single responsibility.

| Component   | Responsibility                    |
| ----------- | --------------------------------- |
| Reader      | Reads records from any source     |
| Transformer | Converts raw records into objects |
| Validator   | Validates business rules          |
| Writer      | Persists data                     |
| Flush       | Completes pending writes          |

Because every stage is independent, applications can replace only the components they need.

---

# Processing Pipeline

A typical import workflow looks like this.

```
       File
         │
         ▼
      Reader
         │
         ▼
    AsyncIterable
         │
         ▼
    Transformer
         │
         ▼
    Domain Object
         │
         ▼
     Validator (Optional)
         │
         ▼
       Writer
         │
         ▼
      Database
```

The framework itself does not assume any storage technology.

A writer may send data to:

* SQL databases
* MongoDB
* Redis
* REST APIs
* Message queues
* Cloud services
* Another file
* Any custom destination

---

# Design Philosophy

`import-service` is designed around several core principles.

## Streaming First

Every record is processed individually using `AsyncIterable`.

This keeps memory usage constant regardless of file size.

---

## Separation of Concerns

Reading, transformation, validation, writing, and logging are independent responsibilities.

Each component can evolve independently.

---

## Extensibility

The framework depends on abstractions rather than implementations.

Applications can replace any stage without modifying the framework.

---

## Performance

The framework is optimized for processing very large datasets.

Instead of checking whether validation exists for every record, the execution path is selected once before processing begins.

Validation enabled:

```
 Reader
    │
    ▼
Transformer
    │
    ▼
Validator
    │
    ▼
 Writer
```

Validation disabled:

```
 Reader
    │
    ▼
Transformer
    │
    ▼
  Writer
```

This avoids unnecessary conditional checks inside the hot processing loop while keeping each execution path specialized for its task.

---

# Quick Start

The simplest import application consists of four steps.

1. Create a reader.
2. Transform each record.
3. Write the result.
4. Execute the importer.

```ts
const importer = new Importer(
    1,
    "customers.csv",
    reader,
    transformer,
    writer,
    writer.flush
)

const result = await importer.import()
```

Example result:

```ts
{
    total: 100000,
    success: 99987
}
```

---

# Two Programming Models

The framework provides two APIs.

## Importer

A lightweight functional API.

Ideal for:

* Scripts
* Scheduled jobs
* Serverless functions
* Small applications
* Javascript or GO developers

---

## ImportService

An object-oriented API based on strategy interfaces.

Ideal for:

* Enterprise applications
* Dependency Injection
* Unit testing
* Large project
* Java developers

Both APIs share the same processing pipeline while supporting different development styles.

---

# Readers

The framework processes data from any source that implements `AsyncIterable`.

This design makes `import-service` independent of file formats, storage systems, and transport protocols.

Typical readers include:

* CSV files
* Fixed-length files
* Database cursors
* REST APIs
* Message queues
* Cloud storage
* Custom readers

```
 CSV File
      │
      ▼
 CSV Reader
      │
      ▼
AsyncIterable
```

```
Database Cursor
      │
      ▼
AsyncIterable
```

```
  REST API
      │
      ▼
AsyncIterable
```

Every reader produces the same output type:

```ts
AsyncIterable<S>
```

Once data becomes an `AsyncIterable`, the remainder of the import pipeline is identical.

This makes the framework highly reusable.

---

# Importer

`Importer` is the lightweight functional API.

Instead of implementing multiple interfaces, applications simply provide functions.

```ts
const importer = new Importer(
    skip,
    filename,
    reader,
    transform,
    write,
    flush,
    handleException,
    logInfo,
    progressSize,
    validate,
    handleError
)
```

This API is ideal for:

* Scheduled jobs
* Small applications
* Scripts
* CLI tools
* Serverless functions

Because it only requires functions, it has very little setup code.

---

## Import Flow

Without validation

```
  Read
    │
    ▼
Transform
    │
    ▼
  Write
```

With validation

```
  Read
    │
    ▼
Transform
    │
    ▼
Validate
    │
    ▼
  Write
```

The execution path is selected once before processing begins.

---

# ImportService

`ImportService` provides the same functionality using strategy interfaces.

```ts
const service = new ImportService(
    skip,
    filename,
    reader,
    transformer,
    writer,
    exceptionHandler,
    logInfo,
    progressSize,
    validator,
    errorHandler
)
```

This API is recommended for:

* Enterprise applications
* Layered architecture
* Dependency Injection
* Unit testing
* Large development teams

Each responsibility is implemented as an independent service.

---

# Strategy Interfaces

The framework depends on abstractions instead of concrete implementations.

```
  Reader

    ↓

Transformer

    ↓

 Validator

    ↓

  Writer
```

Each interface has a single responsibility.

---

## Transformer

Transforms raw input into a domain object.

```ts
interface Transformer<T, S> {
    transform(data: S): Promise<T>
}
```

Examples:

* CSV row → Customer
* Fixed-length record → Product
* JSON → Order
* XML → Employee

---

## Validator

Validates business rules.

```ts
interface Validator<T> {
    validate(data: T): Promise<ErrorMessage[]>
}
```

Typical validation includes:

* Required fields
* Duplicate records
* Business rules
* Data consistency
* Referential integrity

Validation is completely optional.

---

## Writer

Persists imported data.

```ts
interface Writer<T> {
    write(data: T): Promise<number>

    flush?(): Promise<number>
}
```

A writer may store data in:

* SQL databases
* MongoDB
* Redis
* REST APIs
* Kafka
* RabbitMQ
* Files
* Cloud services

The framework is storage-independent.

---

## ErrorHandler

Processes validation failures.

```ts
interface ErrorHandler<T> {
    handleError(
        data: T,
        errors: ErrorMessage[]
    ): Promise<void>
}
```

Typical implementations:

* Error log
* CSV reject file
* Database table
* Monitoring system

---

## ExceptionHandler

Processes unexpected runtime errors.

```ts
interface ExceptionHandler<S> {
    handleException(
        data: S,
        error: any
    ): Promise<void>
}
```

Examples:

* Database connection failure
* Network timeout
* Unexpected parser exception
* Invalid file format

Validation errors and runtime exceptions are intentionally handled separately.

---

# CSV Support

The framework includes built-in support for CSV files.

```
CSV File
    │
    ▼
CSV Reader
    │
    ▼
CSV Parser
    │
    ▼
 Customer
```

or

```
CSV File
    │
    ▼
CSV Reader
    │
    ▼
CSV Transformer
    │
    ▼
 Customer
```

Both APIs integrate seamlessly with the import pipeline.

---

## CSVTransformer

`CSVTransformer` implements the `Transformer` interface.

```ts
const transformer = new CSVTransformer<Customer>(attributes)
```

This allows CSV records to be used directly with `ImportService`.

---

# CSV Attributes

CSV parsing is driven by attribute definitions.

Example:

```ts
const attributes = {
    id: {
        type: "string"
    },
    name: {
        type: "string"
    },
    age: {
        type: "integer"
    },
    active: {
        type: "boolean"
    },
    salary: {
        type: "number"
    },
    birthday: {
        type: "date"
    }
}
```

Attributes define how each field should be converted.

---

# Automatic Type Conversion

The framework automatically converts string values into strongly typed properties.

Supported types include:

* string
* number
* integer
* boolean
* date
* datetime

Example CSV

```csv
1001,John,true,30,1500.75,2025-01-01
```

becomes

```ts
{
    id: "1001",
    name: "John",
    active: true,
    age: 30,
    salary: 1500.75,
    birthday: new Date(...)
}
```

No manual conversion code is required.

---

# Fixed-Length Support

In addition to CSV, the framework provides first-class support for fixed-length files.

```
Fixed-Length File
        │
        ▼
FixedLength Reader
        │
        ▼
FixedLength Parser
        │
        ▼
     Customer
```

or

```
Fixed-Length File
        │
        ▼
FixedLength Reader
        │
        ▼
FixedLength Transformer
        │
        ▼
     Customer
```

The processing pipeline is identical to CSV.

Only the parser changes.

---

# FixedLengthTransformer

```ts
const transformer =
    new FixedLengthTransformer<Customer>(attributes)
```

Integrates fixed-length records directly into the import pipeline.

---

# FixedLengthAttributes

Fixed-length parsing uses a dedicated metadata model.

```ts
const attributes = {
    id: {
        type: "string",
        length: 10
    },

    name: {
        type: "string",
        length: 40
    },

    age: {
        type: "integer",
        length: 3
    },

    salary: {
        type: "number",
        length: 12
    }
}
```

Unlike CSV attributes, every field specifies its length.

Separating `FixedLengthAttributes` from CSV attributes provides:

* Better compile-time safety
* Cleaner APIs
* Clearer intent
* Independent evolution of file formats

Each format has its own metadata model while sharing the same import architecture.

---

# CSVFieldParser

CSV values are converted using `CSVFieldParser`.

It is responsible for converting individual field values according to their attribute definitions.

Examples include:

* String
* Number
* Integer
* Boolean
* Date
* DateTime

---

# FixedLengthFieldParser

Fixed-length records use a dedicated `FixedLengthFieldParser`.

Although it performs similar type conversions, it is separated from `CSVFieldParser` so each format can evolve independently.

Future enhancements such as alignment, padding, packed decimal formats, or custom encodings can be added without affecting CSV processing.

---

# Validation

Validation is an optional stage of the import pipeline.

When validation is enabled, every transformed object is validated before it is written.

```text
  Reader
    │
    ▼
Transformer
    │
    ▼
 Validator
    │
    ▼
  Writer
```

When validation is not required, the framework automatically switches to a dedicated execution pipeline.

```text
  Reader
    │
    ▼
Transformer
    │
    ▼
  Writer
```

This keeps the processing pipeline simple and avoids unnecessary work during large imports.

---

## Creating a Validator
Share the same interface with class `Validator<T>` of [`validation-core`](https://www.npmjs.com/package/validation-core). So, it can work with [`validation-core`](https://www.npmjs.com/package/validation-core) together.

```ts
import { Attributes, Validator } from "validation-core"

interface User {
  id: string
  username: string
  email?: string
}

const userSchema: Attributes = {
  id: {
    length: 11,
  },
  username2: {
    length: 10,
    required: true,
  },
  email: {
    length: 31,
    required: true,
    format: "email",
  },
}

const user: User = {
  id: "001",
  username: "user01",
  email: "user01@gmail.com",
}

const validator = new Validator<User>(userSchema)
validator.validate(user).then((errors) => {
  console.log(`Errors: ${errors}`)
})
```

User can create a custom validator by implementing the `Validator<T>` interface.

```ts
class CustomerValidator implements Validator<Customer> {

    async validate(customer: Customer): Promise<ErrorMessage[]> {
        const errors: ErrorMessage[] = []

        if (!customer.name) {
            errors.push({
                field: "name",
                code: "required",
                message: "Customer name is required."
            })
        }

        if (customer.age < 18) {
            errors.push({
                field: "age",
                code: "invalid",
                message: "Customer must be at least 18 years old."
            })
        }

        return errors
    }

}
```

Returning an empty array indicates that the record is valid.

---

## Validation Flow

```text
 Record
    ↓
Transformer
    ↓
 Validator
    ↓
  Valid ?
    ├── Yes → Writer
    └── No  → ErrorHandler
```

This separation allows invalid records to be processed without interrupting the import.

---

# Error Handling

Business validation failures are handled by an `ErrorHandler`.

```ts
class CustomerErrorHandler
implements ErrorHandler<Customer> {

    async handleError(
        customer: Customer,
        errors: ErrorMessage[]
    ): Promise<void> {

        console.log(customer)
        console.log(errors)

    }

}
```

Typical implementations include:

* Reject files
* Error tables
* Audit logs
* Monitoring systems
* Notification services

Validation errors do not stop the import process.

---

# Exception Handling

Unexpected runtime failures are handled independently from validation errors.

Examples include:

* File access errors
* Network failures
* Database exceptions
* Parser exceptions
* Unexpected runtime errors

```text
  Reader

    ↓

Transformer

    ↓

  Writer

    ↓

ExceptionHandler
```

---

## Creating an ExceptionHandler

```ts
class CustomerExceptionHandler
implements ExceptionHandler<string[]> {

    async handleException(
        record: string[],
        error: any
    ): Promise<void> {

        console.error(error)

    }

}
```

Separating validation failures from runtime exceptions allows applications to respond appropriately to each type of problem.

---

# Progress Reporting

Large imports can take several minutes or even hours.

The framework provides configurable progress reporting so operators can monitor long-running jobs.

Example output:

```text
Import started...

Processed 10,000 records...
Processed 20,000 records...
Processed 30,000 records...
Processed 40,000 records...

Import completed.
```

The reporting interval is configurable.

```ts
const progressSize = 10000
```

Applications may choose any interval depending on file size and operational requirements.

Typical values:

| Records | Usage              |
| ------- | ------------------ |
| 1,000   | Development        |
| 10,000  | Production         |
| 100,000 | Very large imports |

---

# Logging

`import-service` includes a buffered log writer for high-throughput import jobs.

Unlike writing directly to a file for every record, buffered logging reduces disk I/O and improves performance.

Typical uses include:

* Validation failures
* Runtime exceptions
* Rejected records
* Import summaries
* Audit logs

Example:

```ts
const logger = new LogWriter(
    "customers-error.log",
    "./logs"
)
```

---

# Utility Functions

The framework includes utility functions commonly required by import applications.

## File Utilities

* Create readers
* Create write streams
* Create directories

---

## Filename Utilities

Utilities for working with import filenames.

Examples include:

* Extract dates
* Validate filename patterns
* Read filename prefixes

Example:

```text
customers_20250101.csv
```

↓

```text
Date: 2025-01-01
Prefix: customers
```

---

## Date Utilities

Functions for working with dates.

Examples include:

* Parse dates
* Format dates
* ISO conversion
* Date arithmetic

---

## Parsing Utilities

Common parsing helpers.

Examples include:

* Number parsing
* Integer parsing
* Date parsing
* Nullable values

---

## Object Utilities

Utilities for working with imported objects.

Examples include:

* Nullable handling
* Date normalization
* Object formatting

---

# Performance

`import-service` is designed for processing very large datasets.

The framework emphasizes predictable performance while maintaining a clean programming model.

Performance features include:

* Streaming with `AsyncIterable`
* Constant memory usage
* Buffered logging
* Configurable progress reporting
* Minimal object allocation
* Zero runtime dependencies

---

## Specialized Execution Paths

Rather than checking whether validation exists for every record, the framework selects the execution pipeline once before processing begins.

Validation enabled

```text
 Reader

    ↓

Transformer

    ↓

 Validator

    ↓

  Writer
```

Validation disabled

```text
 Reader

    ↓

Transformer

    ↓

  Writer
```

This avoids repeated conditional checks inside the hot processing loop while keeping each execution path specialized.

Although this approach introduces additional implementation code, it minimizes work performed for every imported record, making it better suited for processing hundreds of thousands or millions of records.

---

## Constant Memory Usage

Records are processed one at a time.

```text
  File

    ↓

 Reader

    ↓

One Record

    ↓

Transformer

    ↓

  Writer
```

The framework never loads the entire file into memory.

Memory consumption remains nearly constant regardless of file size.

---

# Design Principles

The architecture follows several fundamental design principles.

## Single Responsibility Principle

Every component has exactly one responsibility.

* Reader
* Transformer
* Validator
* Writer
* ErrorHandler
* ExceptionHandler

---

## Pipeline Architecture

Each stage performs one task before passing the result to the next stage.

```text
 Reader

    ↓

Transformer

    ↓

 Validator

    ↓

  Writer
```

---

## Strategy Pattern

Applications provide implementations for the required interfaces.

This allows each stage to be replaced independently.

---

## Streaming First

Every processing stage is built around `AsyncIterable`.

Streaming enables:

* Large file imports
* Constant memory usage
* Better scalability

---

## Extensibility

The framework depends on abstractions instead of implementations.

Applications can easily support:

* New file formats
* New storage technologies
* New validation rules
* Custom writers
* Custom logging

without changing the framework itself.

---

# Example Architectures

## Import CSV into PostgreSQL

```text
 CSV File
     ↓
 CSV Reader
     ↓
CSVTransformer
     ↓
 Validator
     ↓
PostgreSQL Writer
```

---

## Import Fixed-Length File into MySQL

```text
  Fixed-Length File
         ↓
  FixedLengthReader
         ↓
FixedLengthTransformer
         ↓
     Validator
         ↓
    MySQL Writer
```

---

## Import CSV into MongoDB

```text
  CSV File
      ↓
CSVTransformer
      ↓
MongoDB Writer
```

---

## Import CSV through a REST API

```text
  CSV File
      ↓
CSVTransformer
      ↓
 REST Writer
      ↓
Remote Service
```

The framework is independent of the destination system.

---

# Ecosystem

`import-service` is designed to work with other TypeScript libraries.

Typical data pipeline:

```text
CSV / Fixed-Length
       ↓
 import-service
       ↓
    sql-core
       ↓
   mysql2-core
```

or

```text
     CSV
      ↓
import-service
      ↓
 mysql2-core
      ↓
  Database
```

or

```text
     CSV
      ↓
import-service
      ↓
   REST API
```

The writer determines where imported data is sent.

---

# Roadmap

Future enhancements may include:

* Excel support
* JSON support
* XML support
* Avro support
* Parquet support
* Batch writers
* Parallel processing
* Import statistics
* Progress callbacks
* Import cancellation
* Resume interrupted imports

---

# Ecosystem Integration

This sample demonstrates how several [**core-ts**](https://github.com/core-ts) libraries work together.

| Library                                                            | Purpose                             |
|--------------------------------------------------------------------|-------------------------------------|
| [`config-plus`](https://www.npmjs.com/package/config-plus)         | Configuration management            |
| [`logger-core`](https://www.npmjs.com/package/logger-core)         | Structured logging                  |
| [`validation-core`](https://www.npmjs.com/package/validation-core) | High-performance validation library |
| [`import-service`](https://www.npmjs.com/package/import-service)   | Streaming import framework          |
| [`sql-core`](https://www.npmjs.com/package/sql-core)               | SQL abstraction                     |
| [`mysql2-core`](https://www.npmjs.com/package/mysql2-core)         | MySQL implementation                |
| [`postgres-kit`](https://www.npmjs.com/package/postgres-kit)       | PostgreSQL implementation           |
| [`mongodb-kit`](https://www.npmjs.com/package/mongodb-kit)         | Generic MongoDB repositories        |



Each library focuses on a single responsibility.

That demonstrates the intended layering very well.

---

# Contributing

Contributions, bug reports, feature requests, and pull requests are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Add or update tests.
5. Submit a pull request.

---

# License

MIT License.

---

# Conclusion

`import-service` is more than a CSV parser.

It is a high-performance, streaming import framework that separates reading, transformation, validation, writing, and error handling into independent, reusable components.

Whether importing thousands of records from a CSV file or millions of records from multiple data sources, `import-service` provides a flexible, extensible, and performance-oriented architecture for building enterprise-grade data import applications.
