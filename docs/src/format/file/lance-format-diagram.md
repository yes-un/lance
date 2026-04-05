# Lance File Format Diagram (with Real Data Example)

This document illustrates the Lance v2.1 file format using a concrete example:
a table with **3 columns** and **8192 rows**.

```
Schema:
  Column 0: id       (Int32)
  Column 1: name     (Utf8)
  Column 2: embedding (FixedSizeList[Float32; 128])

8192 rows, e.g.:
  { id: 0,    name: "alice",   embedding: [0.12, 0.55, ..., 0.91] }
  { id: 1,    name: "bob",     embedding: [0.34, 0.78, ..., 0.03] }
  ...
  { id: 8191, name: "zara",    embedding: [0.67, 0.22, ..., 0.45] }
```

## Full File Layout (byte offsets shown on left)

```
Byte Offset
 ┌──────────┐
 │          │
 │  0x0000  │  ╔══════════════════════════════════════════════════════════════╗
 │          │  ║                     DATA PAGES                              ║
 │          │  ║                                                              ║
 │          │  ║  ┌─ Column 0 (id: Int32) ────────────────────────────────┐  ║
 │          │  ║  │  Page 0: rows 0..4095                                 │  ║
 │          │  ║  │    Buffer 0 (mini-block meta): 2 bytes/block           │  ║
 │          │  ║  │      [12-bit word count | 4-bit log2(values)] x N     │  ║
 │          │  ║  │    Buffer 1 (mini-blocks):                             │  ║
 │          │  ║  │      ┌──────────────────────────────────────────────┐  │  ║
 │          │  ║  │      │ Mini-block 0 (4096 values, bitpacked):      │  │  ║
 │          │  ║  │      │   Header: [num_bufs=1][size_0=2048]         │  │  ║
 │          │  ║  │      │   Def levels: (none, all non-null)          │  │  ║
 │          │  ║  │      │   Values: 0,1,2,...,4095 bitpacked to 12b   │  │  ║
 │          │  ║  │      │   = 4096 * 12 bits = 6144 bytes             │  │  ║
 │          │  ║  │      └──────────────────────────────────────────────┘  │  ║
 │          │  ║  │  Page 1: rows 4096..8191  (same structure)            │  ║
 │          │  ║  └───────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ║  ┌─ Column 1 (name: Utf8) ──────────────────────────────┐  ║
 │          │  ║  │  Page 0: rows 0..4095                                 │  ║
 │          │  ║  │    Buffer 0 (mini-block meta)                         │  ║
 │          │  ║  │    Buffer 1 (mini-blocks):                            │  ║
 │          │  ║  │      ┌──────────────────────────────────────────────┐  │  ║
 │          │  ║  │      │ Mini-block 0 (4096 values, FSST+bitpacked): │  │  ║
 │          │  ║  │      │   Header: [num_bufs=2][size_0][size_1]      │  │  ║
 │          │  ║  │      │   Def levels: (none, all non-null)          │  │  ║
 │          │  ║  │      │   Offsets: 4096 x bitpacked offsets         │  │  ║
 │          │  ║  │      │   FSST-encoded bytes: "alice","bob",...      │  │  ║
 │          │  ║  │      └──────────────────────────────────────────────┘  │  ║
 │          │  ║  │    Buffer 2 (FSST symbol table, ~2KB)                 │  ║
 │          │  ║  │  Page 1: rows 4096..8191  (same structure)            │  ║
 │          │  ║  └───────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ║  ┌─ Column 2 (embedding: FixedSizeList[f32;128]) ───────┐  ║
 │          │  ║  │  Page 0: rows 0..4095  (FullZip layout)               │  ║
 │          │  ║  │    Buffer 0 (data, zipped):                           │  ║
 │          │  ║  │      Row 0:   [0.12, 0.55, ..., 0.91]  512 bytes     │  ║
 │          │  ║  │      Row 1:   [0.34, 0.78, ..., 0.03]  512 bytes     │  ║
 │          │  ║  │      ...                                              │  ║
 │          │  ║  │      Row 4095:[0.88, 0.11, ..., 0.62]  512 bytes     │  ║
 │          │  ║  │      = 4096 * 512 = 2,097,152 bytes (~2 MB)          │  ║
 │          │  ║  │  Page 1: rows 4096..8191  (same structure, ~2 MB)     │  ║
 │          │  ║  └───────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ║  ┌─ Global Buffer 0 (FileDescriptor, protobuf) ─────────┐  ║
 │          │  ║  │  Schema {                                              │  ║
 │          │  ║  │    fields: [                                           │  ║
 │          │  ║  │      Field { id: 0, name: "id",        type: Int32 }  │  ║
 │          │  ║  │      Field { id: 1, name: "name",      type: Utf8  }  │  ║
 │          │  ║  │      Field { id: 2, name: "embedding",                │  ║
 │          │  ║  │              type: FixedSizeList[Float32; 128] }       │  ║
 │          │  ║  │    ]                                                    │  ║
 │          │  ║  │  }                                                      │  ║
 │          │  ║  │  length: 8192                                           │  ║
 │          │  ║  └────────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ╠══════════════════════════════════════════════════════════════╣
 │          │  ║                   COLUMN METADATAS                           ║
 │          │  ║  (protobuf-encoded ColumnMetadata per column)                ║
 │          │  ║                                                              ║
 │          │  ║  Column 0 Metadata (id: Int32):                             ║
 │          │  ║  ┌────────────────────────────────────────────────────────┐  ║
 │          │  ║  │ encoding: MiniBlockLayout {                            │  ║
 │          │  ║  │   value_compression: Bitpacking { bits: 13 }          │  ║
 │          │  ║  │   def_compression: None (all non-null)                │  ║
 │          │  ║  │ }                                                      │  ║
 │          │  ║  │ pages: [                                               │  ║
 │          │  ║  │   Page {                                               │  ║
 │          │  ║  │     priority: 0        // row offset of first row      │  ║
 │          │  ║  │     length: 4096       // number of rows               │  ║
 │          │  ║  │     buffer_offsets: [0x0000, 0x0040]                   │  ║
 │          │  ║  │     buffer_sizes:   [32, 6200]                         │  ║
 │          │  ║  │     encoding: MiniBlockLayout { ... }                  │  ║
 │          │  ║  │   },                                                   │  ║
 │          │  ║  │   Page {                                               │  ║
 │          │  ║  │     priority: 4096     // row offset of first row      │  ║
 │          │  ║  │     length: 4096                                       │  ║
 │          │  ║  │     buffer_offsets: [0x1880, 0x18C0]                   │  ║
 │          │  ║  │     buffer_sizes:   [32, 6200]                         │  ║
 │          │  ║  │     encoding: MiniBlockLayout { ... }                  │  ║
 │          │  ║  │   }                                                    │  ║
 │          │  ║  │ ]                                                      │  ║
 │          │  ║  └────────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ║  Column 1 Metadata (name: Utf8):                            ║
 │          │  ║  ┌────────────────────────────────────────────────────────┐  ║
 │          │  ║  │ encoding: MiniBlockLayout {                            │  ║
 │          │  ║  │   value_compression: FSST + Bitpacking                │  ║
 │          │  ║  │   def_compression: None (all non-null)                │  ║
 │          │  ║  │   dictionary: None                                    │  ║
 │          │  ║  │ }                                                      │  ║
 │          │  ║  │ pages: [ Page { priority:0, length:4096, ... },        │  ║
 │          │  ║  │          Page { priority:4096, length:4096, ... } ]    │  ║
 │          │  ║  └────────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ║  Column 2 Metadata (embedding: FixedSizeList[f32;128]):     ║
 │          │  ║  ┌────────────────────────────────────────────────────────┐  ║
 │          │  ║  │ encoding: FullZipLayout {                              │  ║
 │          │  ║  │   bits_per_value: 4096  // 128 * 32 bits              │  ║
 │          │  ║  │   def_compression: None                               │  ║
 │          │  ║  │ }                                                      │  ║
 │          │  ║  │ pages: [ Page { priority:0, length:4096, ... },        │  ║
 │          │  ║  │          Page { priority:4096, length:4096, ... } ]    │  ║
 │          │  ║  └────────────────────────────────────────────────────────┘  ║
 │          │  ║                                                              ║
 │          │  ╠══════════════════════════════════════════════════════════════╣
 │          │  ║            COLUMN METADATA OFFSET (CMO) TABLE               ║
 │          │  ║            16 bytes per column, 3 columns = 48 bytes        ║
 │          │  ║                                                              ║
 │          │  ║  ┌──────────────────────────────────────────────────┐       ║
 │          │  ║  │ Col 0: position=0x00420FC0  size=142 bytes      │       ║
 │          │  ║  │ Col 1: position=0x00421050  size=128 bytes      │       ║
 │          │  ║  │ Col 2: position=0x004210D0  size=96 bytes       │       ║
 │          │  ║  └──────────────────────────────────────────────────┘       ║
 │          │  ║  Layout per entry (little-endian):                          ║
 │          │  ║    [u64 position][u64 size] = 16 bytes                     ║
 │          │  ║                                                              ║
 │          │  ╠══════════════════════════════════════════════════════════════╣
 │          │  ║         GLOBAL BUFFERS OFFSET (GBO) TABLE                   ║
 │          │  ║         16 bytes per buffer, 1 buffer = 16 bytes            ║
 │          │  ║                                                              ║
 │          │  ║  ┌──────────────────────────────────────────────────┐       ║
 │          │  ║  │ Buf 0 (FileDescriptor):                         │       ║
 │          │  ║  │   position=0x00420E00  size=210 bytes            │       ║
 │          │  ║  └──────────────────────────────────────────────────┘       ║
 │          │  ║  Layout per entry (little-endian):                          ║
 │          │  ║    [u64 position][u64 size] = 16 bytes                     ║
 │          │  ║                                                              ║
 │          │  ╠══════════════════════════════════════════════════════════════╣
 │          │  ║                    FOOTER (40 bytes)                         ║
 │          │  ║                                                              ║
 │          │  ║  Offset   Size   Type   Value          Field                ║
 │          │  ║  ──────   ────   ────   ──────────     ──────────────────   ║
 │          │  ║  +0       8      u64    0x00420FC0     Column meta start    ║
 │          │  ║  +8       8      u64    0x00421160     CMO table offset     ║
 │          │  ║  +16      8      u64    0x00421190     GBO table offset     ║
 │          │  ║  +24      4      u32    1              Num global buffers   ║
 │          │  ║  +28      4      u32    3              Num columns          ║
 │          │  ║  +32      2      u16    2              Major version        ║
 │          │  ║  +34      2      u16    1              Minor version        ║
 │          │  ║  +36      4      -      "LANC"         Magic bytes          ║
 │          │  ║                         (0x4C 41 4E 43)                     ║
 │          │  ║                                                              ║
 ├──────────┤  ╚══════════════════════════════════════════════════════════════╝
 │   EOF    │
 └──────────┘
```

## Structural Encoding Detail: Mini-Block (Column 0, Page 0)

```
 Mini-Block Layout for Int32 column "id", Page 0 (4096 rows)
 ─────────────────────────────────────────────────────────────

 Buffer 0: Mini-Block Metadata (index for random access)
 ┌───────────────────────────────────────────────────────┐
 │ Block 0: [12 bits: word_count=768] [4 bits: log2=12] │  = 2 bytes
 │   → 768 * 8 = 6144 bytes, 2^12 = 4096 values        │
 └───────────────────────────────────────────────────────┘
 (Only 1 mini-block since 4096 values fits in one block)

 Buffer 1: Mini-Block Data
 ┌───────────────────────────────────────────────────────┐
 │ Header                                                │
 │   [1 byte: num_bufs = 1]                             │
 │   [2 bytes: buf_0_size = 6144]                       │
 │   [4 bytes padding to 8-byte alignment]               │
 ├───────────────────────────────────────────────────────┤
 │ Compressed Values (bitpacked, 13 bits each)          │
 │   val[0]    = 0000000000000  (0)                     │
 │   val[1]    = 0000000000001  (1)                     │
 │   val[2]    = 0000000000010  (2)                     │
 │   ...                                                 │
 │   val[4095] = 0111111111111  (4095)                  │
 │   Total: 4096 * 13 bits = 6656 bytes                 │
 │   [padding to 8-byte boundary]                       │
 └───────────────────────────────────────────────────────┘
```

## Structural Encoding Detail: FullZip (Column 2, Page 0)

```
 FullZip Layout for Float32[128] column "embedding", Page 0
 ────────────────────────────────────────────────────────────

 Each row = 128 floats x 4 bytes = 512 bytes (fixed width)
 Values are stored contiguously, row-major:

 Buffer 0 (data):
 ┌─────────────────────────────────────────────────────────┐
 │ Row 0:    [0.12][0.55][0.33]...[0.91]  512 bytes       │
 │ Row 1:    [0.34][0.78][0.42]...[0.03]  512 bytes       │
 │ Row 2:    [0.56][0.11][0.89]...[0.77]  512 bytes       │
 │ ...                                                     │
 │ Row 4095: [0.88][0.11][0.66]...[0.62]  512 bytes       │
 ├─────────────────────────────────────────────────────────┤
 │ Total: 4096 rows * 512 bytes = 2,097,152 bytes (2 MB)  │
 └─────────────────────────────────────────────────────────┘

 Random access: row N starts at byte offset N * 512
 No per-block metadata needed (fixed width → direct calculation)
```

## Reading Strategy (2 IOPs typical)

```
 IOP 1: Read tail of file (e.g. last 4 KiB for local, 64 KiB for S3)
 ┌────────────────────────────────────────────────────────────────────┐
 │ Parse footer (last 40 bytes)                                      │
 │   → Learn: 3 columns, 1 global buffer, format v2.1               │
 │   → Locate CMO table, GBO table                                   │
 │                                                                    │
 │ Parse CMO table (48 bytes) → positions of column metadatas        │
 │ Parse GBO table (16 bytes) → position of FileDescriptor           │
 │                                                                    │
 │ Often fits in same read as footer!                                │
 └────────────────────────────────────────────────────────────────────┘

 IOP 2: Read column metadata for requested columns
 ┌────────────────────────────────────────────────────────────────────┐
 │ E.g. reading columns "id" and "embedding":                        │
 │   Read Col 0 metadata (142 bytes) → page locations + encodings    │
 │   Read Col 2 metadata (96 bytes)  → page locations + encodings    │
 │                                                                    │
 │ Also read FileDescriptor (global buffer 0) for schema             │
 └────────────────────────────────────────────────────────────────────┘

 IOP 3+: Read only the data pages you need
 ┌────────────────────────────────────────────────────────────────────┐
 │ E.g. reading rows 5000..5100:                                     │
 │   Col 0: Page 1 covers rows 4096..8191 → read relevant bytes     │
 │   Col 2: Page 1 covers rows 4096..8191                            │
 │     → random access: byte offset = (5000-4096) * 512              │
 │     → read 101 * 512 = 51,712 bytes (not the full 2MB page!)     │
 └────────────────────────────────────────────────────────────────────┘
```

## Encoding Decision Tree

```
                        ┌─────────────────┐
                        │  Column Data    │
                        └────────┬────────┘
                                 │
                    ┌────────────┴────────────┐
                    │ All values identical?   │
                    └────────────┬────────────┘
                          yes/     \no
                         /           \
                 ConstantLayout    Is value > 256 bytes?
                                   /          \
                                 yes           no
                                /               \
                     Is value > 1 MiB?     MiniBlockLayout
                      /          \           (integers, floats,
                    yes           no          booleans, short strings)
                   /               \
              BlobLayout      FullZipLayout
              (images,        (embeddings, vectors,
               documents)      medium binary)
```
