<h1 align="center">
    <b>Mech Server</b>
</h1>

<p align="center">
  <a href="https://pypi.org/project/mech-server/">
    <img alt="PyPI" src="https://img.shields.io/pypi/v/mech-server">
  </a>
  <a href="https://pypi.org/project/mech-server/">
    <img alt="PyPI - Python Version" src="https://img.shields.io/pypi/pyversions/mech-server">
  </a>
  <a href="https://pypi.org/project/mech-server/">
    <img alt="PyPI - Wheel" src="https://img.shields.io/pypi/wheel/mech-server">
  </a>
  <a href="https://github.com/valory-xyz/mech-server/blob/main/LICENSE">
    <img alt="License" src="https://img.shields.io/pypi/l/mech-server">
  </a>
  <a href="https://pypi.org/project/mech-server/">
    <img alt="Downloads" src="https://img.shields.io/pypi/dm/mech-server">
  </a>
</p>
<p align="center">
  <a href="https://github.com/valory-xyz/mech-server/actions/workflows/common_checks.yaml">
    <img alt="Sanity checks and tests" src="https://github.com/valory-xyz/mech-server/actions/workflows/common_checks.yaml/badge.svg?branch=main">
  </a>
  <a href="https://codecov.io/gh/valory-xyz/mech-server">
    <img alt="Coverage" src="https://img.shields.io/codecov/c/github/valory-xyz/mech-server">
  </a>
  <a href="https://flake8.pycqa.org">
    <img alt="flake8" src="https://img.shields.io/badge/lint-flake8-yellow">
  </a>
  <a href="https://github.com/python/mypy">
    <img alt="mypy" src="https://img.shields.io/badge/static%20check-mypy-blue">
  </a>
  <a href="https://github.com/psf/black">
    <img alt="Black" src="https://img.shields.io/badge/code%20style-black-black">
  </a>
  <a href="https://github.com/PyCQA/bandit">
    <img alt="bandit" src="https://img.shields.io/badge/security-bandit-lightgrey">
  </a>
</p>

A CLI to create, deploy and manage Mechs — AI agents that execute tasks on-chain for payment — on the [Olas Marketplace](https://olas.network/mech-marketplace).

> **Note:** The codebase uses the term *service* (from the underlying Open Autonomy framework) interchangeably with *AI agent*.

## Quick Start

```bash
pip install mech-server
mech setup -c <chain>
mech run -c <chain>
```

## Supported Chains

| Chain | Native | OLAS Token | USDC Token | Nevermined |
|-------|--------|------------|------------|------------|
| Gnosis | ✅ | ✅ | ❌ | ✅ |
| Base | ✅ | ✅ | ✅ | ✅ |
| Polygon | ✅ | ✅ | ✅ | ✅ |
| Optimism | ✅ | ✅ | ✅ | ✅ |

## Requirements

- [Python](https://www.python.org/) `>=3.10, <3.12`
- [Docker Engine](https://docs.docker.com/engine/install/) + [Docker Compose](https://docs.docker.com/compose/install/)

## Commands

| Command | Description |
|---|---|
| `mech setup -c <chain>` | Full first-time setup: workspace, agent build, mech deployment, env config, key setup |
| `mech add-tool <author> <name>` | Scaffold a new mech tool |
| `mech prepare-metadata --name <name> -c <chain>` | Recompute package fingerprints, push packages and metadata to IPFS, and write `METADATA_HASH` and `TOOLS_TO_PACKAGE_HASH` to `.env` |
| `mech prepare-metadata --name <name> -c <chain> --offchain-url <url>` | Same as above, also sets the offchain URL in metadata and `.env` |
| `mech prepare-metadata --name <name> -c <chain> --operator-name <op> --operator-domain <host>` | Same as above, also records who operates the mech (`--operator-contact` is optional) |
| `mech prepare-metadata --name <name> -c <chain> --benchmark-url <url> --benchmark <tool> <metric> <window>` | Same as above, also links each tool to its live score (`--benchmark` is repeatable) |
| `mech prepare-metadata --name <name> -c <chain> --expected-cost <tool> <amount>` | Same as above, also publishes what each tool usually costs in base units, as guidance for requesters' caps (`--expected-cost` is repeatable; changes no charge while the packaged Mech serves on-chain requests only; once off-chain requests are enabled, needs `CAP_AND_ACTUAL_ENABLED` set to `true` in `~/.operate-mech/config/config_mech_<chain>.json` so the Mech charges actual cost instead of the full signed cap) |
| `mech prepare-metadata --name <name> -c <chain> --terms-url <url>` | Same as above, also publishes the operator's terms link in the metadata and on off-chain responses |
| `mech prepare-metadata --name <name> -c <chain> --erc8004-agent-id <id>` | Same as above, with the ERC-8004 agent id set by hand instead of resolved from the marketplace |
| `mech update-metadata -c <chain>` | Update the metadata hash on-chain via Safe transaction |
| `mech run -c <chain>` | Run the mech AI agent via Docker |
| `mech stop -c <chain>` | Stop a running mech AI agent |

## Developing a new tool

### New service (no existing mech)

1. Set up the workspace and deploy the mech on-chain:
    ```bash
    mech setup -c <chain>
    ```

2. Scaffold a tool:
    ```bash
    mech add-tool <author> <tool_name> -d "Tool description"
    ```

3. Implement the tool logic in `~/.operate-mech/packages/<author>/customs/<tool_name>/<tool_name>.py`. The scaffold generates a working stub with the correct structure:
    ```python
    ALLOWED_TOOLS = ["tool_name"]

    def run(**kwargs: Any) -> MechResponse:
        prompt = kwargs.get("prompt")
        if prompt is None:
            return error_response("No prompt has been given.")
        result = do_work(prompt)
        context = None
        artifact = None
        callback = None
        return result, prompt, context, artifact, callback
    ```

4. If your tool requires API keys or other secrets, add them to `~/.operate-mech/.env`.

5. **(Optional)** Publish a URL that routes to the mech's HTTP server (`localhost:8000`) in the mech's on-chain metadata, so that clients can discover it. The packaged mech serves on-chain requests only and answers off-chain requests with a `503`, so setting the URL does not turn off-chain requests on:
    ```bash
    mech prepare-metadata --name <name> -c <chain> --offchain-url <url>
    ```
    Alternatively, set `MECH_OFFCHAIN_URL` in `~/.operate-mech/.env.<chain>` and run `prepare-metadata` without the flag.

6. Generate and publish metadata (to IPFS), then update the on-chain registry. `--name` is the human-readable mech name and is required:
    ```bash
    mech prepare-metadata --name <name> -c <chain>
    mech update-metadata -c <chain>
    ```

7. Run:
    ```bash
    mech run -c <chain>
    ```

### Existing service (mech already running)

1. Stop the service:
    ```bash
    mech stop -c <chain>
    ```

2. Scaffold, implement, and set any required API keys (same as steps 2–4 above).

3. Generate and publish metadata (to IPFS), then update:
    ```bash
    mech prepare-metadata --name <name> -c <chain>
    mech update-metadata -c <chain>
    ```

4. Restart:
    ```bash
    mech run -c <chain>
    ```

## Documentation

Find the full tutorial (tool development, publishing, sending requests) at [stack.olas.network](https://stack.olas.network).
