# Insi — Deterministic Pre-Audit Verification & Autonomous CI

**Insi** is Incord's zero-AI deterministic verification, local GitHub CI runner (`insi ci`), and autonomous quality engine. It catches build failures, broken source-map/private-boundary policies, malformed inputs, and test regressions before an LLM auditor or human reviewer ever spends a token.

> This public repository hosts **documentation, public issue tracking, and SHA-256 verified binary releases** for Insi. To integrate Insi into your TypeScript or Python workflows, install the official thin SDK below.

---

## Install via Official SDK

### TypeScript / Node.js (`@incordai/sdk`)
```bash
npm install @incordai/sdk
```

```ts
import { IncordClient } from "@incordai/sdk";

const incord = new IncordClient();

// Run deterministic zero-AI pre-audit verification on a repo or Docker container
const report = await incord.insi.check(process.cwd());
if (!report.passed) {
  console.error("Insi findings:", report.findings);
}

// Run the repository's GitHub workflow steps locally
const ci = await incord.insi.ci({ repo: process.cwd() });
```

### Python (`incord-sdk`)
```bash
pip install incord-sdk
```

```python
from incord import IncordClient

incord = IncordClient()
report = incord.insi.check(".")
print("Passed:", report.passed, "Findings:", report.findings)
```

---

## Key Capabilities
- **`insi check [--repo <dir> | --docker <cid>] [--stage tests|security|all] [--require-committed] --json`** — Staged deterministic pre-audit verification: cheap test/build gates (`watch.toml`, TypeScript `tsc`, Rust `cargo check --tests`, Go `go vet`, Python `pytest`/`py_compile`, shell `bash -n`) followed by committed security probes (JSON/source-map integrity, private-boundary mutation probes, OWASP HTML5 sanitizer output probes, malformed-input crash resilience).
- **`insi ci`** — Runs your repository's own `.github/workflows/*.yml` steps locally on your machine before you push.
- **`insi doctor` & `insi context`** — Environment diagnostics and repository health context.

## Links
- **Official SDK v0.2.2 (TypeScript & Python):** https://github.com/incordai/incord-sdk
- **npm:** https://www.npmjs.com/package/@incordai/sdk
- **PyPI:** https://pypi.org/project/incord-sdk/
- **Documentation:** https://incord.ai/docs
- **Benchmarks:** https://incord.ai/benchmarks · https://github.com/incordai/watchman-benchmarks
- **Watchman v1.0.8 (Desktop + Linux Headless CLI bundling Insi + Inmem + Inveda + Incode + Inbrowse + Inagent):** https://incord.ai/download
- **Security & Vulnerability Reports:** security@incord.ai
