# List all entries (v1.0.0)

**NOTE**: The example below shows how to use the `keepass-reader-windows-amd64.exe` (for Windows amd64) command-line tool.
Please replace the exécutable with the appropriate executable for your system.

```
keepass-reader-windows-amd64.exe list .\doc\data\database.kdbx
```

> - You can use the sample database in the [`doc\data`](../data) folder. The password is `dev`.
> - You may also specify the output format with the `--format` option: `keepass-reader-windows-amd64.exe list .\doc\data\database.kdbx --format="text"`.
>   However, the default format is `text`.
>
> You can use the sample database in the [`doc\data`](../data) folder. The password is `dev`.

**Result as text**:

```text
[1] /Password 1
[2] /password 2
[3] /group 1/Password 1
[4] /group 1/password 2
[5] /group 1/group 2/password 2
[6] /group 1/group 2/Password 1
[7] /group 3/Password 10
[8] /group 3/password 20
```

**Result as JSON** (if `--format=json`):

```json
[
  {
    "id": 1,
    "label": "/Password 1"
  },
  {
    "id": 2,
    "label": "/password 2"
  },
  {
    "id": 3,
    "label": "/group 1/Password 1"
  },
  {
    "id": 4,
    "label": "/group 1/password 2"
  },
  {
    "id": 5,
    "label": "/group 1/group 2/password 2"
  },
  {
    "id": 6,
    "label": "/group 1/group 2/Password 1"
  },
  {
    "id": 7,
    "label": "/group 3/Password 10"
  },
  {
    "id": 8,
    "label": "/group 3/password 20"
  }
]
```

