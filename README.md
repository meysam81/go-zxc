<h1 align="center">go-zxc</h1>

<p align="center">
  <strong>Go bindings for ZXC, a lossless compressor that is slow to compress and fast to decompress: for data you write once and read many times, such as assets, bundles and firmware. It is a cgo package, so it needs a C compiler.</strong>
</p>

<p align="center">
  <a href="https://github.com/meysam81/go-zxc/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/meysam81/go-zxc/ci.yml?branch=main&label=CI&logo=githubactions&logoColor=white&style=flat-square"></a>
  <a href="https://github.com/meysam81/go-zxc/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/meysam81/go-zxc?label=release&logo=github&style=flat-square"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/meysam81/go-zxc?style=flat-square"></a>
  <a href="https://developer.mend.io/github/meysam81/go-zxc"><img alt="Renovate" src="https://img.shields.io/badge/renovate-enabled-1f8b4c?logo=renovatebot&logoColor=white&style=flat-square"></a>
  <br>
  <a href="go.mod"><img alt="Go version" src="https://img.shields.io/github/go-mod/go-version/meysam81/go-zxc?logo=go&logoColor=white&style=flat-square"></a>
  <a href="https://pkg.go.dev/github.com/meysam81/go-zxc"><img alt="Go reference" src="https://img.shields.io/badge/pkg.go.dev-reference-007d9c?logo=go&logoColor=white&style=flat-square"></a>
  <a href="#install"><img alt="cgo required" src="https://img.shields.io/badge/cgo-required-informational?style=flat-square"></a>
  <a href="https://codecov.io/gh/meysam81/go-zxc"><img alt="Coverage" src="https://img.shields.io/codecov/c/github/meysam81/go-zxc?logo=codecov&logoColor=white&style=flat-square"></a>
</p>

Most compressors spend about the same effort in both directions. [ZXC](https://github.com/hellobertrand/zxc)
does not: it takes more time to compress so that decompressing is cheap. That suits data you
compress once, at build or release time, and decompress on every read. go-zxc lets a Go program
use it with one `go get`; the C source is bundled, so there is nothing to install besides a C
compiler. If you compress data that is read once or never, pick something else.

ZXC's author publishes decompression benchmarks against LZ4 and zstd, per CPU, in the
[upstream README](https://github.com/hellobertrand/zxc#benchmarks). Those figures measure the C
library, not this binding, and this repository does not repeat or reproduce them.

## Install

```sh
go get github.com/meysam81/go-zxc
```

You need a C compiler (gcc or clang) and `CGO_ENABLED=1`, which is the Go default when a compiler
is on the path. Keep in mind:

- With `CGO_ENABLED=0` the package compiles to nothing and your build fails with
  `undefined: zxc.Compress`.
- Cross-compiling needs a C cross-compiler for the target. A plain
  `GOOS=linux GOARCH=arm64 go build` on an amd64 machine fails in `runtime/cgo`.
- The CI workflow runs the tests on Ubuntu and macOS, with Go 1.21 up to the latest release.
  Windows is not tested. The commands in this README were run on Linux amd64 with gcc.

The module bundles ZXC v0.3.1; `zxc.Version()` returns `0.3.1`. Upstream has released 1.x since.

## Quick start

Compress a byte slice and get it back:

```go
package main

import (
	"bytes"
	"fmt"
	"log"

	"github.com/meysam81/go-zxc"
)

func main() {
	data := bytes.Repeat([]byte("hello, zxc. "), 1000)

	compressed, err := zxc.Compress(data, nil)
	if err != nil {
		log.Fatal(err)
	}

	// Decompress allocates the size you pass, so keep the original size with the compressed bytes.
	// Passing 0 guesses ten times the compressed size, too small for data this repetitive.
	restored, err := zxc.Decompress(compressed, len(data), nil)
	if err != nil {
		log.Fatal(err)
	}

	fmt.Printf("%d -> %d bytes, round trip ok: %v\n", len(data), len(compressed), bytes.Equal(data, restored))
}
```

Output:

```text
12000 -> 93 bytes, round trip ok: true
```

A `nil` options argument means level 3 with a checksum.

## Options

`Compress`, `CompressTo`, `Decompress` and `DecompressTo` take an `*zxc.Options`:

| Field      | Meaning                                                             |
| ---------- | ------------------------------------------------------------------- |
| `Level`    | One of the four levels below. Zero means `LevelDefault`.            |
| `Checksum` | Store a checksum when compressing and verify it when decompressing. |

`Checksum` is on only when you pass `nil` options. A non-nil `Options` with the field left out
turns it off. `StreamOptions` adds `Threads`, the number of worker threads; zero uses one per CPU
core.

| Level | Constant        | Intent                               |
| ----- | --------------- | ------------------------------------ |
| 2     | `LevelFast`     | Fastest compression, largest output  |
| 3     | `LevelDefault`  | The default                          |
| 4     | `LevelBalanced` | Between default and compact          |
| 5     | `LevelCompact`  | Smallest output, slowest compression |

Any other level returns `ErrInvalidLevel`. On a 117 KB sample of C source, the four levels
produced 46.9 KB, 39.1 KB, 38.9 KB and 36.5 KB, in that order.

To avoid an allocation, compress into a buffer you own:

```go
opts := &zxc.Options{Level: zxc.LevelCompact, Checksum: true}

dst := make([]byte, zxc.CompressBound(len(data)))
n, err := zxc.CompressTo(dst, data, opts)
if err != nil {
	log.Fatal(err)
}
compressed := dst[:n]
```

`DecompressTo(dst, compressed, opts)` is the matching call and returns the number of bytes
written.

## Streaming files

For files too large to hold in memory, `StreamCompress` and `StreamDecompress` copy between two
`*os.File` values with a multi-threaded pipeline and return the number of bytes written:

```go
in, err := os.Open("big.dat")
if err != nil {
	log.Fatal(err)
}
defer in.Close()

out, err := os.Create("big.dat.zxc")
if err != nil {
	log.Fatal(err)
}
defer out.Close()

n, err := zxc.StreamCompress(in, out, &zxc.StreamOptions{Level: zxc.LevelDefault, Checksum: true})
if err != nil {
	log.Fatal(err)
}
log.Printf("wrote %d compressed bytes", n)
```

## API

The full reference is on [pkg.go.dev](https://pkg.go.dev/github.com/meysam81/go-zxc). Every
function can be called from several goroutines at once. Errors are the `Err...` variables in the
package, for example `ErrDecompression` for corrupt data and
`ErrBufferTooSmall` for a destination that cannot hold the result; compare them with
`errors.Is`.

## Benchmarks

`go test -bench=. -benchmem -run '^$'` runs the repository's benchmarks. They compress and
decompress a 45 KB string that repeats one sentence, so the throughput is far higher than real
data would give, and they do not compare against any other codec. One run on a desktop AMD
Ryzen 5 3600 (Linux amd64, gcc), shortened:

```text
BenchmarkCompress-12      120583    19725 ns/op   2281.42 MB/s   49152 B/op   1 allocs/op
BenchmarkDecompress-12     72565    17948 ns/op   2507.21 MB/s   49152 B/op   1 allocs/op
BenchmarkStreamCompress-12   535  3231969 ns/op    139.23 MB/s     400 B/op   7 allocs/op
```

Repeated runs on the same machine differed by nearly a factor of two (2.3 to 4.2 GB/s for
`BenchmarkCompress`), so treat them as a smoke test, not a
measurement. Benchmark your own data before you choose a level.

## Other Go options for ZXC

Upstream ships its own Go binding, `github.com/hellobertrand/zxc/bindings/go`, which also uses
cgo. Its README lists a community decoder written in pure Go, no cgo,
[chmike/zxc-go](https://github.com/chmike/zxc-go). This repository has not compared either with this module.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) to build and update the bundled C source. Please report
vulnerabilities privately, as [SECURITY.md](SECURITY.md) describes.

## License

go-zxc is [Apache-2.0](LICENSE). The bundled ZXC source in `internal/czxc` is Copyright (c) 2025,
Bertrand Lebonnois, under the BSD 3-Clause license.

---

If go-zxc saved you a build step, a [star](https://github.com/meysam81/go-zxc) helps other people
find it.
