# Small Web Goggle

A Brave Search Goggle built from [Kagi's Small Web list](https://github.com/kagisearch/smallweb/blob/main/smallweb.txt).

The generated `smallweb.goggle` keeps only sites that appear in the Small Web list.

## Usage

Build the Goggle:

```sh
deno task build
```

Then submit it to Brave Search:

```sh
deno task submit
```

## Automation

The GitHub Actions workflow in `.github/workflows/update.yaml` runs daily: it rebuilds
`smallweb.goggle`, force-pushes it as a single commit to the orphan `goggle-data` branch
when the upstream list has changed, and then submits the updated Goggle. The generated
file is hosted at
`https://raw.githubusercontent.com/T1ckbase/smallweb-goggle/refs/heads/goggle-data/smallweb.goggle`.
