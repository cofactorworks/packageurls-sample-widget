# AGENTS.md

packageurls-sample-widget is a fixture repository of minimal package-manager manifests for many language ecosystems.
The samples let packageurls routing and verification code inspect realistic package identity files without depending on every toolchain.
Most files are declarative fixtures rather than buildable projects.
The root Go module is the executable verification surface used by CI.

## Verification

CI runs:

```sh
go vet ./...
go test ./...
go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 ./...
```

Run those commands for changes to Go code, `go.mod`, or CI.
Choose the narrowest applicable checks for manifest-only or configuration-only changes, and say exactly which checks ran.
Do not weaken or bypass a check to make it pass.

## Compound Engineering

`docs/solutions/` holds documented solutions to past problems, organized by category with YAML frontmatter such as `module`, `tags`, and `problem_type`.
Agents consult it when working in an area that already has an entry rather than on every task.

After a solved, verified problem, offer once to invoke the `ce-compound` skill at the completion checkpoint when the work corrected a wrong belief about how something behaves: an approach that failed, a review finding that exposed a real defect, or an assumption, document, or first diagnosis that turned out wrong. A naming, style, or preference change does not count. Work that went as first planned does not need the offer. Do not judge whether the lesson deserves a document: `ce-compound` decides whether it qualifies and what holds it (a test, a lint rule, a coding standard, or a learning), and writes nothing when nothing qualifies. Offer at the checkpoint so what it writes can ship in the PR that produced it, and only where the repository treats captured learnings as tracked, committed knowledge.

Write every report, summary, or handoff to the user through the `ce-noslop` skill. This applies when you are the top-level agent writing to the user, not when you are a subagent reporting to its caller. Do not apply it to code, config, verbatim quotes, or text the user asked to post as written.
