# lipuq

lipuq is a small TypeScript tool for missed score on cron schedules: it reads input, reports what it finds, and exits with a clear status code.

lipuq: compact cron utility for missed score (typescript)


## Links

- [Releases](https://github.com/tahuq/cevo/releases) and [wiki](https://github.com/tahuq/cevo/wiki)

## Why

The tool exists because daylight-saving transitions can skip or repeat a scheduled hour. A related trap is that some implementations accept seconds as a sixth field and others reject it.

## Install

```sh
npm install github:tahuq/cevo
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lipuq input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N expressions |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Quiet hours spanning midnight need wrap-around logic.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- @reboot and other macros are not portable across schedulers.
- Time zones must be explicit or the host clock decides.

## FAQ

**What about very large inputs?**
It streams expressions where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Daylight-saving transitions can skip or repeat a scheduled hour. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. @reboot and other macros are not portable across schedulers. Time zones must be explicit or the host clock decides.

## Example report

```
lipuq: expression 1: warn - daylight-saving transitions can skip or repeat a scheduled h
lipuq: expression 2: ok - some implementations accept seconds as a sixth field and oth
lipuq: expression 3: warn - quiet hours spanning midnight need wrap-around logic
lipuq: expression 4: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
lipuq: expression 5: warn - @reboot and other macros are not portable across schedulers
lipuq: expression 6: ok - time zones must be explicit or the host clock decides
lipuq: expression 7: warn - daylight-saving transitions can skip or repeat a scheduled h
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
