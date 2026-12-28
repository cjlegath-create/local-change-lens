# Local Change Lens

Local Change Lens compares two CSV snapshots by a stable identifier. It is an early-stage, self-contained browser tool for reviewing inventory lists, catalogs, or other tabular exports without sending the files to a server.

## Getting started

Download index.html from this repository and open it in a modern browser. No installation, build step, account, or network connection is needed after the file is downloaded. JavaScript must be enabled.

Choose an older and newer UTF-8, comma-separated CSV, each with a unique header row. Each file may be up to 5 MB. Select Load files, then choose a shared stable key column whose values uniquely identify the same records in both snapshots. Select Compare snapshots, review the counts and expand the entries to inspect changes.

Try an example provides sample data; Run self-checks exercises built-in checks.

## How comparison works

Keys and values are compared exactly, including case and whitespace. Missing or duplicate keys stop comparison. Rows present only in the newer file are added; rows present only in the older file are removed. Matched rows are changed if a shared column differs, otherwise unchanged in shared columns.

Added and removed columns are reported separately; matched rows compare shared columns only. Counts include all rows, but details show at most 100 rows per category in source order.

## Privacy and limits

Files are read in the browser and are not uploaded or saved by this tool. Close or reload the page to clear the data. This is an early-stage review aid, not an audit guarantee. Check important results against the original data.

## License

MIT. See LICENSE.
