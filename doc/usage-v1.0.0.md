# Usage V1.0.0

**NOTE**: The example below shows how to use the `keepass-reader-windows-amd64.exe` (for Windows amd64) command-line tool.
Please replace the executable with the appropriate executable for your system.

```
keepass-reader-windows-amd64.exe help                                       
version: 1.0.0 (windows-amd64)

Usage:
  keepass-reader list <database> [--format=text|json]
  keepass-reader get <database> <id> [options]
  keepass-reader help
  keepass-reader version

Commands:
  list    List entries with their IDs and paths.
  get     Show an entry by its ID from list.
  help    Show this help without a database or password.
  version Show the version.

Options for list and get:
  --format=text|json  Output format (default: text).

Options for get:
  --user             Show username.
  --password         Show password.
  --url              Show URL.
  --notes            Show notes.
  --attributes       Show custom attributes.
  --files            Save attachments.
  --output=<dir>     Attachment output directory (default: current directory).

If no fields are selected for get, all fields are shown and attachments are saved.
```

Examples:

- [List all entries with their IDs and paths](v1.0.0/action-list.md)
- [Get the data associated with a given entry identified by its ID](v1.0.0/action-get.md)
