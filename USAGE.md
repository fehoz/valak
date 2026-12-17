# Using valak

This usage guide shows how to run valak on Markdown files, from a one-off table trace check to a step in a CI job.

```sh
npx valak input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N files |
| `--strict` | fail on the first problem instead of collecting all of them |
