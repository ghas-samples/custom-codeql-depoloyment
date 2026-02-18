# Custom CodeQL Deployment

A comprehensive walkthrough for running **custom CodeQL queries** in GitHub Advanced Security using **query packs** and **query suites**.

---

##  Walkthrough

**[→ Read the full walkthrough](docs/walkthrough.md)**

The walkthrough covers:
- What query packs and query suites are and how they differ
- How to create, publish, and consume query packs
- How to write query suites to select, filter, and compose queries
- How to integrate both into GitHub Actions advanced setup workflows
- Side-by-side comparison and guidance on when to use each
- Best practices for organizations

---

##  Repository Structure

```
.
├── README.md
├── docs/
│   └── walkthrough.md              # ← The full walkthrough
│
└── examples/
    ├── query-pack/                  # Complete query pack example
    │   ├── qlpack.yml               #   Pack manifest
    │   ├── src/
    │   │   ├── security/            #   Security queries
    │   │   │   ├── HardcodedSecret.ql
    │   │   │   └── SqlInjection.ql
    │   │   └── quality/             #   Quality queries
    │   │       └── MissingAsyncErrorHandling.ql
    │   └── suites/                  #   Query suites inside the pack
    │       ├── default.qls
    │       ├── full-scan.qls
    │       └── security-only.qls
    │
    ├── query-suites/                # Standalone query suite examples
    │   ├── extend-builtin-suite.qls       # Extend a built-in suite
    │   ├── multi-pack-composition.qls     # Combine queries from multiple packs
    │   ├── exclude-noisy-queries.qls      # Exclude specific queries
    │   ├── cwe-focused.qls                # Filter by CWE tags
    │   ├── using-reusable-filter.qls      # Use reusable filter files
    │   └── reusable-filters/
    │       └── high-precision-security.yml # Shared filter definitions
    │
    ├── workflows/                   # GitHub Actions workflow examples
    │   ├── basic-custom-queries.yml       # Simplest: built-in suite + custom pack
    │   ├── advanced-config-file.yml       # Config-file driven
    │   ├── inline-config.yml              # Everything inline in the workflow
    │   └── enterprise-multi-language.yml   # Multi-language + multi-registry
    │
    └── config-files/                # CodeQL config file examples
        ├── basic-config.yml               # Minimal config
        ├── per-language-packs.yml         # Language-specific packs
        ├── disable-defaults.yml           # Full control (disable defaults)
        └── enterprise-multi-registry.yml  # Multi-registry (GHES + ghcr.io)
```

---

## Quick Start

### Option 1: Use a built-in suite (simplest)

Add `queries: security-extended` to your CodeQL workflow:

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    queries: security-extended
```

### Option 2: Use a published query pack

Add a `packs:` key pointing to your org's published pack:

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    packs: my-org/security-queries@^1.0.0
```

### Option 3: Use a custom query suite

Create a `.qls` file and reference it:

```yaml
- uses: github/codeql-action/init@v4
  with:
    languages: javascript-typescript
    queries: ./.github/codeql/suites/my-suite.qls
```

---

## Key Concepts at a Glance

| | Query Pack | Query Suite |
|---|---|---|
| **What** | A package of queries | A selection of queries |
| **Contains** | `.ql` files + `qlpack.yml` | Filter rules in a `.qls` file |
| **Distributed via** | GitHub Container Registry | Git repository or inside a pack |
| **Versioned** |  SemVer |  (inherits pack version) |
| **Workflow key** | `packs:` | `queries:` |
| **Best for** | Sharing across repos/org | Filtering & composing queries |

---

## Further Reading

- [Customizing your advanced setup](https://docs.github.com/en/code-security/code-scanning/creating-an-advanced-setup-for-code-scanning/customizing-your-advanced-setup-for-code-scanning)
- [Creating CodeQL query suites](https://docs.github.com/en/code-security/codeql-cli/using-the-advanced-functionality-of-the-codeql-cli/creating-codeql-query-suites)
- [Customizing analysis with CodeQL packs](https://docs.github.com/en/code-security/codeql-cli/getting-started-with-the-codeql-cli/customizing-analysis-with-codeql-packs)
- [CodeQL documentation](https://codeql.github.com/docs/)
