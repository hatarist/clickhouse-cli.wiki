## 0.1.9 (2017-01-25)
 - Added INTO OUTFILE support
 - Added (an optional; enabled by default) pager for the data display

## 0.1.8 (2017-01-06)
 - Added basic field autocompletion (subqueries aren't supported yet)
 - Added TSV* format alias support
 - Display elapsed execution time even if exception was caught
 - Get server's version on connect & display it (instead of the useless `SELECT 1`)
 - Fixed `\ps` command to make it compatible with 1.1.54115+
 - Fixed syntax highlighting

## 0.1.7.2 (2016-11-29)
 - Fixed non-interactive mode

## 0.1.7.1 (2016-11-29)
 - Removed CSV formatter
 - Improved query parser
 - Fixed `\kill` command

## 0.1.7 (2016-11-29)
 - Add `SET` query emulation
 - Add query termination on Ctrl+C
 - Add `show_formatted_query` and `highlight_output` options
 - Add `[settings]` section to `.clickhouse-cli.rc`

## 0.1.6 (2016-11-23)
 - Added `\ps` and `\kill` commands
 - Improved query parser and syntax highlighting
 - Added query display

## 0.1.5 (2016-11-21)
 - Fixed `setup.py`

## 0.1.4 (2016-11-21)
 - Added `--settings` parameter
 - Added IPython-like Ctrl+D / Ctrl+C behaviour
 - Improved multiquery parser (by using `sqlparse`)
 - Improved non-interactive mode

## 0.1.3 (2016-10-31)
 - Added a `.clickhouse-cli.rc` configuration file
 - Added HTTP compression for SELECT queries
 - Improved autocompletion (`OPTIMIZE`)
 - Improved syntax highlighting
 - Added `\d+` and `\c` commands
 - Fixed multiline mode
 - Fixed query parser

## 0.1.2 (2016-10-15)
 - Added `\d`, `\l`, `\?` commands
 - Improved autocompletion (`SHOW`)
 - Fixed `INSERT ... VALUES` query execution
 - Fixed non-interactive mode

## 0.1.1 (2016-10-10)
 - Added keyword/database/table autocompletion

## 0.1.0 (2016-10-10)
 - Initial release \o/