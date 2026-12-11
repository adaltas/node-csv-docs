---
title: Option objname
navtitle: objname
description: Option "objname" associates records using one of the fields as keys.
keywords:
  - csv
  - parse
  - options
  - objname
  - index
  - position
  - name
  - field
---

# Option `objname`

The `objname` option associates records using one of the fields as keys.

With the `columns` option, the field is identified by its column name. It must be a string or a buffer. Without the `column` option, the field is identified by its index position. It must be a number.

- Type: `string` | `Buffer` | `number`
- Optional
- Default: `undefined`
- Since: early days
- Related: [`column`](/parse/options/column/), [`info`](/parse/options/info/), [`raw`](/parse/options/raw/) &mdash; see [Available Options](/parse/options/#available-options)

The option is compatible with the `raw` and `info` options.

## As a column name

Field names reference one of the record property. Thus, they require the usage of the column option to generate records as object literal instead of array.

Below, [the `objname` option is a string](https://github.com/adaltas/node-csv/blob/master/packages/csv-parse/samples/option.objname.column.js) and it defines the `c2` column:

`embed:packages/csv-parse/samples/option.objname.column.js`

## As an index name

Index names reference a record field by its position. Thus, records must be generated as arrays.

Below, [the `objname` option is a number](https://github.com/adaltas/node-csv/blob/master/packages/csv-parse/samples/option.objname.index.js) and it defined the field in the second position at index `1`:

`embed:packages/csv-parse/samples/option.objname.index.js`

## Repeated key values

When the synchronous or callback API collects records into an object with
`objname`, a later record with the same key replaces the earlier record. This
does not reduce the number of records parsed from the CSV, but it reduces the
number of properties in the returned object.

For example, download `csv-permit-duplicate-id.csv` from this
[four-record CSV comparison](https://spreadsheettoapp.ai/guides/csv-to-keyed-json).
The fictional sample contains two records whose `permit_id` is `0007`,
one at Harbor, east and a later one at Studio.

```js
import assert from "node:assert";
import { readFileSync } from "node:fs";
import { parse } from "csv-parse/sync";

const input = readFileSync("csv-permit-duplicate-id.csv");
const rows = parse(input, { columns: true });
const keyed = parse(input, { columns: true, objname: "permit_id" });

assert.equal(rows.length, 4);
assert.equal(new Set(rows.map((row) => row.permit_id)).size, 3);
assert.equal(Object.keys(keyed).length, 3);
assert.equal(keyed["0007"].site, "Studio");
assert.equal(rows[0].site, "Harbor, east");
```

If repeated key values are not allowed in your data, check their uniqueness
before collecting records into a keyed object. If every record must be
preserved, parse without `objname` and apply an explicit grouping strategy. The
stream API, in contrast, emits a key-record pair for each record when
`objname` is set, so the consumer decides how to handle repeated keys.
