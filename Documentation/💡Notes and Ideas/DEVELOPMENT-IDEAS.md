# Development ideas: DATATYPE.wireless.SOUNDbase

Directions that the code and its history show. Planned work lives in the APK.audio roadmap, not here.

## One record shape for two sources
The CSV export and the PDF report give the same `SoundbaseChannel` (`SRC/importer/src/lib.rs:15`). The panel then needs one table for both workers.

## Keep the PDF next to the CSV
`test_data/` holds one report as CSV and as the PDF it came from. The pair is a ready fixture for any reader of the same data.

## Header names are the schema
`Columns::from_header` accepts several spellings of the frequency column (`SRC/importer/src/lib.rs:69`). A new export spelling is one more name in that list.

## A worker is a job, not a service
The worker holds no file and serves no path. A caller sends bytes and gets a document (`SRC/src/lib.rs:48`). The same parser therefore runs from a panel, a script or a test. The runner supplies session, resubscribe, busy answer and self test (ROAD-3472 is cited at `SRC/src/lib.rs:100`).

## A plan becomes presence
An imported file is turned into carriers on the same tree that radios use (ROAD-3519, `SRC/src/carriers.rs:4`). A reader that knows one radio then knows a planned one. The status stays `discovered`, so a plan never looks like a unit that answered.
