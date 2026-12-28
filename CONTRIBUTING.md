# Contributing

Read [AGENTS.md](AGENTS.md) and [.editorconfig](.editorconfig) before making changes.
Keep changes focused, preserve contract pins unless explicitly updating them, and update the corresponding documentation.
Use Java 25 and Maven 3.9, or Docker Engine with Git for the following checks.

## Ordinary build and formatting

From the repository root, use a dedicated contract checkout:

```bash
CONTRACT=$(mktemp -d /tmp/arp-java-contract.XXXXXX)
git clone https://github.com/alxarafe/arp-contract.git "$CONTRACT"
git -C "$CONTRACT" checkout --detach "$(cat contract.ref)"
mkdir -p /tmp/arp-java-m2
docker run --rm --user "$(id -u):$(id -g)" -e MAVEN_CONFIG=/tmp \
    -v "$PWD:/work" -v /tmp/arp-java-m2:/m2 \
    -v "$CONTRACT:/contract:ro" -w /work \
    maven:3.9-eclipse-temurin-25 \
    mvn -B -Dmaven.repo.local=/m2 -Darp.contract.path=/contract spotless:check clean verify
```

The contract checkout and Maven cache remain available after the container exits.

## Physical artifact policy

Run against a committed candidate in a checkout with Git history:

```bash
docker run --rm -v "$PWD:/repo:ro" -w /repo python:3.12 \
    sh -ec '
        git config --global --add safe.directory /repo
        pip install -r providers/requirements-audit.txt
        export PYTHONDONTWRITEBYTECODE=1
        python providers/tests/test_generated_physical_guard.py
        python providers/check-generated-physical.py --tree HEAD
    '
```

The Git trust setting and installed Python dependencies are confined to the disposable container.

## SQL integration

Follow the [SQL provider guide](docs/public/en/providers/sql.md) for opt-in integration checks using both pinned
contract revisions. Review the engine prerequisites before starting. Do not run these checks against production data.

## Review

Review the complete staged diff, run `git diff --cached --check`, and report the checks executed and their limitations.
Keep both README files synchronized and preserve historical evidence. Do not claim runtime conformance based solely
on static checks or historical reports. See the [quality index](docs/qa/README.md).
