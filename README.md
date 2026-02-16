# canton-dev-guide

An opinionated, single-page developer guide for Canton Network. Covers Daml smart contracts, audited contract patterns, Canton Coin tokenomics, deployment paths, and security best practices.

## View

- **GitHub Pages**: [https://johnlilic.github.io/canton-dev-guide](https://johnlilic.github.io/canton-dev-guide)
- **Local**: open `index.html` in any browser

## Sections

1. **Network Overview** — Canton's privacy model, composability, and finality guarantees
2. **Getting Started** — Scaffolding a project with `create-canton-app`, prerequisites, file structure
3. **Daml Fundamentals** — Templates, choices, signatories, the propose-accept pattern
4. **Contract Patterns** — All 6 audited patterns: AccessControl, Escrow, Multisig, Vesting, Timelock, Voting
5. **Testing** — Daml Script tests, authorization failures with `submitMustFail`, time-dependent logic with `setTime`
6. **Canton Coin** — Burn-and-mint equilibrium, app builder allocation, Featured App 100x multiplier
7. **Deployment Path** — ScratchNet → DevNet → TestNet → MainNet
8. **CI/CD** — GitHub Actions pipeline with Daml SDK caching and DAR artifact upload
9. **Security** — Time manipulation, missing state guards, deadline checks (from the canton-patterns audit)
10. **Resources** — Links to official docs, tools, and community repos

## Canton Foundry

This project is part of Canton Foundry, a collection of open-source tools for Canton Network development:

| Repo | Description |
|------|-------------|
| [canton-patterns](https://github.com/JohnLilic/canton-patterns) | 6 audited Daml contract patterns with 45 tests and security audit report |
| [create-canton-app](https://github.com/JohnLilic/create-canton-app) | CLI scaffolder for Canton Daml projects |
| [canton-ci-templates](https://github.com/JohnLilic/canton-ci-templates) | CI/CD pipeline templates for Canton projects |
| **canton-dev-guide** | This repo — single-page developer reference |

## License

BSD-0-Clause
