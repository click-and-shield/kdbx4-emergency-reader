# Compilation under Linux and macOS

```bash
version = "1.0.0"
os = "linux"
arch = "amd64"
echo $version
echo $os
echo $arch
go build -ldflags "-X keepass-reader/internal/cli.buildDate=$(date -u +%Y-%m-%dT%H:%M:%SZ) -X keepass-reader/internal/cli.version=${version}" -o keepass-reader-${os}-${arch}.exe .
```
