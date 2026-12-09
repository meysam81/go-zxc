# Contributing

Thanks for looking. go-zxc is a small project with one maintainer, so a little coordination saves
both of us time.

- **Bugs:** open an issue with what you did, what you expected and what happened. A fix is welcome
  as a pull request.
- **Features:** open an issue first. Not every idea fits, and it is better to find out before you
  write the code.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).
- **Bugs in ZXC itself** (the C library) belong in
  [hellobertrand/zxc](https://github.com/hellobertrand/zxc).

## Build and test

You need Go and a C compiler. The ZXC C source is committed in `internal/czxc`, so a plain clone
builds and tests without any extra step:

```sh
go build ./...
go test ./...
go test -bench=. -benchmem -run '^$'
```

`zxc_cgo.c` includes the C files from `internal/czxc`, and `zxc.go` and `stream.go` hold the cgo
flags.

## Update the bundled ZXC

`vendor/zxc` is a git submodule pointing at the upstream repository, and `internal/czxc` is a copy
of its headers and sources. To update:

```sh
git submodule update --init vendor/zxc
git -C vendor/zxc checkout v<version>
just vendor
```

`just vendor` copies the `.c` and `.h` files from `vendor/zxc` into `internal/czxc` and rewrites
the `../../include/` includes. The recipe uses `#!/bin/bash`, so on a system without `/bin/bash`
(NixOS, for example) run its body with `bash` instead. Then run the tests, and check that
`zxc.Version()` reports the new version. Renovate's bump pull requests change only `.gitmodules`:
the copy in `internal/czxc` stays on the old version until you run these steps.

## Pull requests

- Keep a pull request to one change, with tests for what it changes.
- Run `go test ./...` and `golangci-lint run` before you push. The pre-commit hooks in
  `.pre-commit-config.yaml` include `golangci-lint` and `prettier`.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`): releases and the changelog are generated from them.

## License

By contributing you agree that your contribution is licensed under the
[Apache License 2.0](LICENSE), the license of this project.
