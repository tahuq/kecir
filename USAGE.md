# kecir usage

Use kecir when you want nosniff check on media types to fail loudly in CI instead of quietly in production.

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
