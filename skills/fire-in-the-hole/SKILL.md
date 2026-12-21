---
name: fire-in-the-hole
description: Run scope-it and go-for-it for the current work.
license: MIT
disable-model-invocation: true
---

# fire-in-the-hole

/engineering:go-for-it builds the work and lands it as one pull request from this session, so invoke /skills:scope-it with that settled: go-for-it builds the work next, in this session, and lands it as one pull request. When scope-it reports the scope settled, invoke go-for-it with what it settled. Otherwise end there, reporting why go-for-it did not run: the user changed those decisions at scope-it's route confirmation, so its single pull request no longer fits, or scope-it stopped before the scope was settled, naming where its route continues.
