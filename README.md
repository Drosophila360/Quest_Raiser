# Quest Raiser

Quest Raiser is a Solidity funding protocol centered on `FundMe` and `PriceConverter`. The supplied repository context names these contracts, but does not include their source, tests, configuration, or `Makefile`; implementation-specific behavior is therefore not asserted here.

## Architecture & Core Contracts

```text
FundMe  ── uses ──>  PriceConverter
	▲                      ▲
	└── deployed by scripts┴── configuration supplied by helper scripts
```

The contract and script names above are taken from the project brief. The exact call flow, oracle feed pair, deployment configuration, and helper-script names must be confirmed against `src/` and `script/` before documenting them.

## Smart Contract Mechanics & Security

The available context does not establish the funding threshold, access-control rules, custom errors, modifiers, events, oracle validation, or withdrawal implementation. In particular, no claims are made about feed denomination, stale-price checks, reentrancy protections, or gas optimizations. Review `src/` and the tests before relying on or auditing these properties.

## Repository Layout

```text
src/        Solidity contracts
script/     Deployment and helper scripts
test/       Foundry tests
foundry.toml Foundry configuration
Makefile    Project automation targets
```

## Quickstart & Testing

Install the project's declared dependencies and use Foundry:

```sh
forge install
forge build
forge test
```

Fork-test commands and required RPC environment variables depend on the actual test files and are not specified here.

## Deployment & Verification

Use the deployment and verification targets defined in the repository's `Makefile`; target names and required arguments are not available in the supplied context. For key management, Foundry supports encrypted keystores through `cast wallet` (for example, `cast wallet import <account>`). Do not place private keys in the README, shell history, or committed configuration.

## Security Disclaimer & License

This README is not a security audit. Review the contracts, tests, and deployment configuration before funding or deploying the protocol. No license information was supplied; consult the repository's license file or project owner for applicable terms.

Contact: [Email](mailto:drosophilamelanogaster380@gmail.com) · [X](https://x.com/AlexMutham75513)
