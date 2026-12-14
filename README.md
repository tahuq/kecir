# kecir

Use kecir when you want nosniff check on media types to fail loudly in CI instead of quietly in production.

Nosniff check checks for media types (typescript, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

What goes wrong in practice: browsers sniff content and may ignore a declared type unless nosniff is set; and separately, type and subtype are case-insensitive, parameter values may not be.

## Setup

```sh
npm install github:tahuq/kecir
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx kecir sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N types |
| `--apply` | write fixes to a new file |

## Checks

- Multipart boundaries must not appear inside any part body.
- Application/octet-stream is the safe default for unknown binary data.
- File extensions map to types differently across operating systems.
- Parameters like charset are part of the media type and change its meaning.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Browsers sniff content and may ignore a declared type unless nosniff is set. Type and subtype are case-insensitive, parameter values may not be. Multipart boundaries must not appear inside any part body. Application/octet-stream is the safe default for unknown binary data. File extensions map to types differently across operating systems. Parameters like charset are part of the media type and change its meaning.

## Example run

```
[OK] kecir type=1 browsers sniff content and may ignore a declared type unless
[WARN] kecir type=2 type and subtype are case-insensitive, parameter values may 
[OK] kecir type=3 multipart boundaries must not appear inside any part body
[OK] kecir type=4 application/octet-stream is the safe default for unknown bin
[WARN] kecir type=5 file extensions map to types differently across operating sy
[FIXABLE] kecir type=6 parameters like charset are part of the media type and chang
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Everything is a command-line option. Unclear input is flagged rather than interpreted.

## Releases

- No release yet.
