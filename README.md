# Repro for electron/electron#55368

On GitHub-hosted `macos-latest` runners (3 cores, macOS 26), Electron 45
sometimes hangs during startup: the renderer logs
`Available number of cores: 3` and then nothing, and the page never loads.
44.12.1 hasn't hung there. It doesn't reproduce on a fast local Mac.

`run.js` starts a localhost server and launches the prebuilt Electron binary
(the default app, no custom main process) with a `file://` page several times
in a row. The page loads one local script and one `http://localhost` script,
which calls back to the server. A launch that doesn't call back within 30s
counts as hung.

```sh
npm install
npx install-electron
node run.js
```

Options (environment variables):

- `RUNS`: launches (default 5)
- `STOP_FILE`: stop launching once this file exists
- `TIMEOUT_MS`: time before a launch counts as hung (default 30000)
- `ELECTRON_LOG_DIR`: write Chromium's verbose log (`--v=1`) for each launch
- `ON_HANG=poke`: for a hung launch, wait 10s more, then send
  `SIGSTOP`/`SIGCONT` to the browser process and wait 5s, then to the renderer
  and wait 10s, logging when it recovers
- `SAMPLE_ON_HANG=1`: on macOS, `sample` every Electron process of a launch
  that is still hung, into `ELECTRON_LOG_DIR`
- `VARIANT=testem`: use `page-testem.html`, the page structure of
  [testem](https://github.com/testem/testem)'s Electron example, where the
  hang was first seen

The [workflow](.github/workflows/repro.yml) runs it on `macos-latest` while
keeping the runner's CPU busy, as in testem's CI where the hang was seen, and
uploads the logs and samples of failing jobs.
