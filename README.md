# webby

A small Go HTTP service used for testing and demos: hello-world JSON with build
identity, a brew list endpoint, health checks, and a webhook counter.

## Endpoints

- `GET /` — hello-world JSON including commit, build time, and release version
- `GET /brews` — brew list JSON
- `GET /healthz` — uptime, or 503 before the server is ready
- `POST /webhook` — webhook receiver; counts hits via OpenTelemetry

Listens on `:5000` by default (`-port` flag to change).

## Run it

```sh
docker run -p 5000:5000 ghcr.io/undeadops/webby:latest
```

## Image tags

| Tag | Behaviour |
|---|---|
| `latest` | Moves to the highest semver tag; updated only on tagged releases |
| `<version>` (e.g. `1.2.3`) | Exact release, immutable |
| `v<major>.<minor>` (e.g. `v1.2`) | Rolling pointer to the newest release in that minor series |
| `main-<shortsha>` | Per-commit build from `main` |

Images are published to `ghcr.io/undeadops/webby` for linux/amd64 and linux/arm64.

## Develop

```sh
make build          # compile to bin/webby with version info baked in
make run            # build and run on :5000
make test           # go test with race detector
```

## Release

Push a version tag and CI does the rest:

```sh
git tag v1.0.0 && git push origin v1.0.0
```

The [release workflow](.github/workflows/release.yml) builds the multi-arch image,
publishes `:<version>` and `:v<major>.<minor>`, and moves `latest` when the tag is
the highest semver in the repo. Pushes to `main` produce `main-<shortsha>` images only.

## CI

[ci.yml](.github/workflows/ci.yml) runs gofmt, `go vet`, and `go test -race` on every
push and pull request against `main`.
