# Adding a project to the benchmark hub

Run Go benchmarks **in the project repo** so `github-action-benchmark` records that project's commit, not a hash from `moov-io/benchmarks`.

Most listed libraries follow the ACH template below: a `make bench` target writes `output.txt`, and the workflow stores `docs/bench/data.js` on the `bench-data` branch. Watchman is different. It has no `make bench` target, and `.github/workflows/bench.yml` runs the `go test` commands directly for the common, OFAC, and CSL US suites.

ACH is a good template for a new library:

- workflow: `.github/workflows/bench.yml`
- command: `make bench` writes `output.txt`
- results: `docs/bench/data.js` on the `bench-data` branch (default branches require PRs, so Actions cannot push results to `master`)
- hub: [moov-io.github.io/benchmarks](https://moov-io.github.io/benchmarks/) fetches `docs/bench/data.js` from each repo

## 1. Curate the suite

Do not `-bench .` on packages that turned unit tests into `Benchmark*` helpers. Track hot paths only: parse/write of large files, merge, search, marshal.

For a library that uses `make bench`:

```make
.PHONY: bench
bench:
	go test . -count=6 -cpu=2 -run '^$$' -bench '^(BenchmarkHotPath|BenchmarkOther)' -benchmem > output.raw.txt
	python3 scripts/bench-median.py output.raw.txt | tee output.txt
```

`-count=6 -cpu=2` produces six samples at `GOMAXPROCS=2`. `scripts/bench-median.py` (copy from `moov-io/ach`) collapses those to one median line per benchmark so `github-action-benchmark` stores a single point. Add `output.txt` and `output.raw.txt` to `.gitignore`.

If you need more than one suite, you can follow Watchman and put the `go test` commands in the workflow instead of a `make bench` target.

## 2. Workflow

Copy `.github/workflows/bench.yml` from `moov-io/ach`. Keep:

- action pins by commit SHA
- `permissions: {}` at workflow level; `contents: write` and `deployments: write` on the job
- `persist-credentials: false` on checkout
- `fetch-depth: 50` so the job can walk past previous result commits
- `gh-pages-branch: bench-data` (not `master`; default branches require PRs)
- `ref:` set to the last commit whose message does not contain `benchmark result`
- `runs-on: ubuntu-24.04`
- `alert-threshold: "150%"`
- `comment-on-alert: true` so that a result of 150% or worse, compared with the previous stored value, leaves a comment on the measured commit
- `fail-on-alert: false` so that an alert does not fail the job
- `alert-comment-cc-users: "@adamdecaf"` so that the comment notifies @adamdecaf
- `summary-always: true` so each run shows a comparison in the job log
- `paths-ignore: ['docs/bench/**']` on the project's existing `push` CI so result commits do not re-run the test matrix

Add a Renovate rule that leaves `runs-on` in `bench.yml` unchanged. A change of runner image shifts the baseline and makes history hard to compare. See the `ubuntu` / `github-runners` rule in `moov-io/ach`.

## 3. Hub catalog

Add a source in `docs/dashboard.js` in this repository:

```js
{
  id: "yourlib",
  title: "yourlib",
  repo: "moov-io/yourlib",
  urls: ["https://raw.githubusercontent.com/moov-io/yourlib/bench-data/docs/bench/data.js"],
}
```

Also update the project table and the hot-path summary in [`README.md`](../README.md) of this repository.

GitHub Pages on the project is optional. The hub reads `raw.githubusercontent.com`.
