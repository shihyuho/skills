# fire-in-the-hole

Explicitly invoke `fire-in-the-hole` to run `scope-it` and `go-for-it` for the current work. `scope-it` settles the scope with `go-for-it` already set to build it next as one pull request from this session, and shows you its route before anything is written. `go-for-it` runs only once the scope is settled; changing that delivery at the route, or a route that continues in a new session, finishes with `scope-it` and skips `go-for-it`.

## Usage

```text
$fire-in-the-hole
```

Requires the installed `skills:scope-it` and `engineering:go-for-it` skills.
