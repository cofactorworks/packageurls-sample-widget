---
title: The Go module is the executable verification surface
applies_when:
  - changing go.mod, widget.go, or CI verification
  - claiming that a repository change is verified
tags: [go, ci, verification]
---

The root Go module is the only sample implementation CI executes.
Keep `widget.go` simple and keep the module path aligned with the repository's packageurls fixture purpose.
CI must continue to run `go vet ./...`, `go test ./...`, and `go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...`.
Do not turn the other ecosystem manifests into parallel implementations unless the task explicitly expands the fixture into executable samples.
