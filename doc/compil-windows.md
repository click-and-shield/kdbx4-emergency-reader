# Compilation under Windows

```powershell
$buildDate = (Get-Date).ToUniversalTime().ToString("yyyy-MM-dd'T'HH:mm:ss'Z'")
$version = "1.0.0"
$os = "windows"
$arch = "amd64"
echo $buildDate
echo $version
echo $os
echo $arch
go build -ldflags "-X keepass-reader/internal/cli.buildDate=$buildDate -X keepass-reader/internal/cli.version=$version" -o keepass-reader-$os-$arch.exe .
```
