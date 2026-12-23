# Get entry's data (v1.0.0)

**NOTE**: The example below shows how to use the `keepass-reader-windows-amd64.exe` (for Windows amd64) command-line tool.
Please replace the exécutable with the appropriate executable for your system.

## Get all data

```
keepass-reader-windows-amd64.exe get .\doc\data\database.kdbx 1
```

> Please note that the value 1 is the entry's ID in the database (see command [list](action-list.md)).
>
> This is equivalent to:
> 
> ```
> keepass-reader-windows-amd64.exe get .\doc\data\database.kdbx 1  --user --password --url --notes --attributes --files
> ```

**Result as text**:

```
user: user
password: passwod
url: https://example.com
notes:
This is a note.
files: 
```

**Result as JSON** (if `--format=json`):

```json
{
  "attributes": {},
  "files": [],
  "notes": "This is a note.",
  "password": "passwod",
  "url": "https://example.com",
  "user": "user"
}
```

> With attributes: `keepass-reader-windows-amd64.exe get .\doc\data\database.kdbx 3 --format=json`
> 
> ```json
> {
>   "attributes": {
>     "att1": "value1",
>     "att2": "value2"
>   },
>   "files": [],
>   "notes": "This is a note.",
>   "password": "passwod",
>   "url": "https://example.com",
>   "user": "user"
>   }
> ```

## Get only the user and password

```
keepass-reader-windows-amd64.exe get .\doc\data\database.kdbx 1 --user --password
```

**Result as text**:

```
user: user
password: passwod
```

**Result as JSON** (if `--format=json`):

```json
{
  "password": "passwod",
  "user": "user"
}
```

## Get only the custom attributes

```
keepass-reader-windows-amd64.exe get .\doc\data\database.kdbx 3 --attributes
```

**Result as text**:

```
attribute att1: value1
attribute att2: value2
```

**Result as JSON** (if `--format=json`):

```json
{
  "attributes": {
    "att1": "value1",
    "att2": "value2"
  }
}
```
