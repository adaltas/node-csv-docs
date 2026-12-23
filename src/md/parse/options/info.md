---
title: Option info
navtitle: info
description: Option "info" generates two properties info and record to provide additional context information.
keywords:
  - csv
  - parse
  - options
  - bom
  - utf
  - unicode
  - utf8
---

# Option `info`

The `info` option provide additional context. Instead of generating records, in the form of objects literal or arrays, it generates two properties, `info` and `record`. The `info` property is a snapshot of the [info object](/parse/info/) at the time the record was created. The `record` property is the actual record.

Note, it can be used conjointly with the raw option.

- Type: `boolean`
- Optional
- Default: `false`
- Since: 4.0.0
- Related: [`cast`](/parse/options/cast/), [`on_record`](/parse/options/on_record/), [`raw`](/parse/options/raw/) &mdash; see [Available Options](/parse/options/#available-options)

## Example

When the [`info` option is activated](https://github.com/adaltas/node-csv/blob/master/packages/csv-parse/samples/option.info.js) with the value `true`, field is made of the two properties `info` and `record`:

`embed:packages/csv-parse/samples/option.info.js`

If `info` was `false`, the assertion would have been:

```js
assert.deepStrictEqual(records, [['a', 'b', 'c']])
```

## Resume a file after a saved record

The parser may read ahead, so `parser.info.bytes` can already include later
records. With `info: true`, each record's own `info.bytes` counts the bytes
through that record, including its delimiter if present. Add the stream's
starting offset to get the position of the next record in the file.

This example reads an unchanged UTF-8 file without a BOM and with an `id,name`
header. When resuming past the header, supply the same [column names](/parse/options/columns/)
so the parser keeps the first record it reads.

```js
import { createReadStream } from "node:fs";
import { pipeline } from "node:stream/promises";
import { parse } from "csv-parse";

export function importFile(path, start, save) {
  return pipeline(
    createReadStream(path, { start }),
    parse({ info: true, columns: start === 0 ? true : ["id", "name"] }),
    async (records) => {
      for await (const { record, info } of records) {
        await save(record, start + info.bytes);
      }
    },
  );
}
```

Start with `await importFile(path, 0, save)`. Have `save` commit the record and
its next offset together before resolving. On restart, pass the last committed
offset for that file as `start`. For example, after `id,name\n1,café\n` the next
record starts at byte 16 because `é` occupies two UTF-8 bytes.
