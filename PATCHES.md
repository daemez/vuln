# vuln, patched

Upstream: golang/vuln (`golang.org/x/vuln`), tag `v1.9.0`, commit `e672cbe8fbc8c76e28fcb6db0efd9ce354e0dac5`
(BSD-3-Clause, upstream's `LICENSE` and `PATENTS` as they are). The module path is unchanged, so a `replace` to this
fork keeps naming `golang.org/x/vuln` at upstream's version: a vulnerability of upstream's is told on it, and a newer
upstream is seen as for any module. Kept: the whole module as upstream ships it.

| file | change | why |
|---|---|---|
| `internal/vulncheck/packages.go` `findModule` | of the modules whose path matches a package, the longest path is taken; upstream returned the first one met | the modules are walked in map order, so when one module's path is the prefix of another's (`go.opentelemetry.io/otel` and `go.opentelemetry.io/otel/sdk`), a package was assigned to either at random between runs on the same input, and the fixed version stated for a finding changed with it. Upstream's own line says it: `//TODO: not first match, best match...` |
| `scan/patched.go` | new: the constant `Patched` | the words a caller records beside upstream's version, since a replaced module reports upstream's version |

Still so in upstream `v1.11.0` (read 2026-12-14). To be offered upstream.
