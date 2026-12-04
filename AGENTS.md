# AGENTS.md

Spring 6 (Spring Boot 3.5) **project template** (Java 25) — a starting point for new Spring Boot projects with a
pre-configured build/CI/deploy setup. Single Maven module, groupId `ch.dboeckli.template`, package
`ch.dboeckli.template`. App on port `8080`.

## Build & test commands

- Full build: `./mvnw clean verify` — spring-javaformat + Spotless format checks, unit (`*Test`) and
  integration (`*IT`) tests, Helm lint/template.
- Unit tests only: `./mvnw test`. Single test: `./mvnw test -Dtest=ActuatorInfoTest#methodName`.
- `./mvnw clean install` additionally builds the Docker image and packages the Helm chart into
  `target/helm/repo/`. Skip the Docker build with `-Dskip.docker.build=true`.
- Start locally: `./mvnw spring-boot:run` (app on `:8080`).

After changing code, always verify: run the relevant Maven goal above and report its output
(evidence, not just "done").

## Formatting is enforced (fails the `validate` phase)

- Java: Spring Java Format → fix with `./mvnw spring-javaformat:apply`.
- Everything else (pom.xml, `**/*.md`, json, `src/main/resources/application*.yaml`, `**/*.sh`):
  Spotless → fix with `./mvnw spotless:apply`.
- Spotless flexmark also formats markdown, so this file and any `.md` edits must stay flexmark-clean;
  run `./mvnw spotless:apply` after editing markdown.

## Sandbox build quirk (background)

This sandbox mounts the repo via filesystem passthrough, which blocks symlinks — Spotless's
`npm install` (prettier) would fail with `EPERM` unless npm skips bin links. The sandbox kit sets
`npm_config_bin_links=false` globally (`spec.yaml` → `environment.variables`), so no manual export
is needed here. On a normal host (Windows/CI) this does not apply either.

## Test conventions

- `*Test` = unit (surefire); `*IT` = integration (failsafe). A `*Test` class will not run during
  `verify`'s failsafe phase and vice versa.
- `TestClassOrderer` + `LocaleExtension` (in `src/test/java/.../test/config`) order test classes
  (unit → IT) and force `Locale.US`.

## Deployment

- Helm-only: chart in `helm-charts/`, packaged to `target/helm/repo/`, release name = artifactId,
  namespace `spring-6-project-template`, NodePort `30080`.
- CI pins Helm `v4.3.2` via `azure/setup-helm` before the first Helm call (runner default is Helm 3).
  The sandbox kit ships Helm 4 as `helm`, so `-Dhelm.executable=helm4` is no longer needed.
- CI (`.github/workflows/`): `maven-build.yml` builds + deploys snapshots and triggers
  `deploy-and-test-cluster.yml`; `release.yml` runs the Maven release.
- Dependency updates are managed via `.github/dependabot.yml` and `.github/renovate.json`; validate
  changes with `renovate-config-validator`.
