# benchmarks

This repository is the dashboard for Moov OSS Go benchmark history: [moov-io.github.io/benchmarks](https://moov-io.github.io/benchmarks/). It does not contain a benchmark harness and it has no Go packages.

Each library runs its own suite on a schedule and stores `docs/bench/data.js` on a `bench-data` branch (default branches require PRs). The commit on the chart is the library commit that was measured.

| Project | Suite | Results |
| --- | --- | --- |
| [ACH](https://github.com/moov-io/ach) | `make bench` in `moov-io/ach` | [data](https://github.com/moov-io/ach/tree/bench-data/docs/bench) |
| [cryptfs](https://github.com/moov-io/cryptfs) | `make bench` in `moov-io/cryptfs` | [data](https://github.com/moov-io/cryptfs/tree/bench-data/docs/bench) |
| [iso8583](https://github.com/moov-io/iso8583) | `make bench` in `moov-io/iso8583` | [data](https://github.com/moov-io/iso8583/tree/bench-data/docs/bench) |
| [metro2](https://github.com/moov-io/metro2) | `make bench` in `moov-io/metro2` | [data](https://github.com/moov-io/metro2/tree/bench-data/docs/bench) |
| [pamspr](https://github.com/moov-io/pamspr) | `make bench` in `moov-io/pamspr` | [data](https://github.com/moov-io/pamspr/tree/bench-data/docs/bench) |
| [bertlv](https://github.com/moov-io/bertlv) | `make bench` in `moov-io/bertlv` | [data](https://github.com/moov-io/bertlv/tree/bench-data/docs/bench) |
| [signedxml](https://github.com/moov-io/signedxml) | `make bench` in `moov-io/signedxml` | [data](https://github.com/moov-io/signedxml/tree/bench-data/docs/bench) |
| [tr31](https://github.com/moov-io/tr31) | `make bench` in `moov-io/tr31` | [data](https://github.com/moov-io/tr31/tree/bench-data/docs/bench) |
| [wire20022](https://github.com/moov-io/wire20022) | `make bench` in `moov-io/wire20022` | [data](https://github.com/moov-io/wire20022/tree/bench-data/docs/bench) |
| [Watchman](https://github.com/moov-io/watchman) | [`.github/workflows/bench.yml`](https://github.com/moov-io/watchman/blob/master/.github/workflows/bench.yml) | [data](https://github.com/moov-io/watchman/tree/bench-data/docs/bench) |

The hub also has Watchman views for [common](https://moov-io.github.io/benchmarks/?project=watchman), [OFAC](https://moov-io.github.io/benchmarks/?project=watchman-ofac), and [CSL US](https://moov-io.github.io/benchmarks/?project=watchman-csl).

What we keep in the suite is the hot path, not every `Benchmark*` helper that used to be a unit test. ACH tracks large-file read/write, merge, build, and field parse/format. cryptfs tracks AES and gzip. iso8583 tracks marshal/unpack. metro2 tracks file read. pamspr tracks streaming writers. bertlv tracks tag lookup. signedxml tracks XML encryption. tr31 tracks key unwrap. wire20022 tracks ISO 20022 parse/write. Watchman tracks search, scoring, and list ingest.

## Reading the results

The numbers are Go microbenchmarks from `go test -bench`. They are not service throughput, not HTTP request rates, and not a capacity plan for a production process. Most suites call library functions in process. Watchman's `BenchmarkAPI_Search` is also in-process; it does not start an HTTP load test.

Each stored point is the median of six samples. The workflow runs `go test` with `-count=6 -cpu=2`, so `GOMAXPROCS` is 2. `scripts/bench-median.py` in each project reduces those samples to one line per benchmark with these units:

- `ns/op`: nanoseconds for one operation (lower is better)
- `B/op`: bytes allocated for one operation (lower is better)
- `allocs/op`: heap allocations for one operation (lower is better)

To convert `ns/op` to operations per second, calculate `1e9 / (ns/op)`. For example, `819 ns/op` is about 1,220,000 operations per second on that runner.

The jobs run on GitHub-hosted `ubuntu-24.04` runners. Shared runners have noise, so a small change from one day to the next can be noise, not a real regression. The hub trend compares the latest point to the median of up to 10 earlier runs so that one noisy job does not set the direction.

Benchmark names come from each library. A name such as `PPD_200_batches_100000_entries` describes the input that the test uses (here, a PPD file with 200 batches and 100,000 entries).

From 21 October 2026, the ACH nightly job ran on `ubuntu-26.04` after a grouped dependency update. Points after that date are not directly comparable with earlier `ubuntu-24.04` points. This hub keeps `ubuntu-24.04` as the documented runner.

## Run it yourself

You need Go (see the project's `go.mod`) and Python 3. The median script is `scripts/bench-median.py` in each project.

For every listed library except Watchman, clone the project and run:

```
make bench
```

`make bench` writes `output.raw.txt` (the six samples) and `output.txt` (the median lines). On GitHub-hosted runners, recent jobs took about 7 minutes for ACH and under 2 minutes for smaller libraries such as cryptfs, iso8583, and metro2. Your machine can be faster or slower.

Watchman has no `make bench` target. The commands are in [`.github/workflows/bench.yml`](https://github.com/moov-io/watchman/blob/master/.github/workflows/bench.yml). On GitHub-hosted runners, recent full jobs took about 10 minutes. The OFAC and CSL US suites may download lists. If a package fails to build, install the Linux libraries that the workflow installs: `libgl1-mesa-dev`, `libwayland-dev`, `libxkbcommon-dev`, and `xorg-dev`.

Common suite:

```
go test ./pkg/search/... -short -count=6 -cpu=2 -bench BenchmarkDebugSimilarity -run '^$' -benchmem > output.raw.txt
go test ./internal/search/... -short -count=6 -cpu=2 -bench Benchmark_Search/dynamic -run '^$' -benchmem >> output.raw.txt
go test ./internal/search/... -short -count=6 -cpu=2 -bench Benchmark_SearchDebug -run '^$' -benchmem >> output.raw.txt
go test ./internal/search/... -short -count=6 -cpu=2 -bench BenchmarkAPI_Search -run '^$' -benchmem >> output.raw.txt
go test ./internal/stringscore/... -short -count=6 -cpu=2 -bench Benchmark -run '^$' -benchmem >> output.raw.txt
go test ./internal/postalpool/... -short -count=6 -cpu=2 -bench BenchmarkPostalPool -run '^$' -benchmem >> output.raw.txt
go test ./internal/norm/... -short -count=6 -cpu=2 -bench Bench -run '^$' -benchmem >> output.raw.txt
python3 scripts/bench-median.py output.raw.txt | tee output.txt
```

OFAC suite:

```
go test ./pkg/sources/ofac/... -short -count=6 -cpu=2 -bench Benchmark -run '^$' -benchmem > output.raw.txt
python3 scripts/bench-median.py output.raw.txt | tee output.txt
```

CSL US suite:

```
go test ./pkg/sources/csl_us/... -short -count=6 -cpu=2 -bench Benchmark -run '^$' -benchmem > output.raw.txt
python3 scripts/bench-median.py output.raw.txt | tee output.txt
```

[adding-a-project.md](./docs/adding-a-project.md) is the checklist for another repo.

`docs/bench/ach` and `docs/bench/cryptfs` in *this* repo are an archive of runs from when the hub executed other modules. Those points are labeled in the UI; their Git SHAs are commits in `moov-io/benchmarks`.
