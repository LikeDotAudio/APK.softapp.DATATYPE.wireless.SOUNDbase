# Character: DATATYPE.wireless.SOUNDbase

The code is small and careful. It would rather say nothing than say something the file did not say.

## It reads names, not positions
"Where each field sits in this export, read from its header row by name, so a report whose columns are reordered (or carry an extra one) still maps right." (`SRC/importer/src/lib.rs:56`)

## It is strict about what a frequency is
"A value outside it is a spacing, a channel number or a typo, not a carrier." (`SRC/importer/src/lib.rs:51`)

## It counts what it could not read
Each row that is not blank and not a channel goes into `skipped_rows` (`SRC/importer/src/lib.rs:32`). The answer is never a silent short list.

## The family voice
The carrier code is the same in all five wireless workers. It says "THE SAME PATH PLUGIN.WIFI TAKES." (`SRC/src/carriers.rs:11`) A file import and a live radio scan speak one tree. It also says "Nothing here is guessed" (`SRC/src/carriers.rs:65`).
