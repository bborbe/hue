# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/errors to v1.7.5, github.com/bborbe/http to v1.29.3, github.com/bborbe/log to v1.7.13, github.com/bborbe/metrics to v0.6.19, github.com/bborbe/run to v1.13.3, github.com/bborbe/sentry to v1.11.5, github.com/bborbe/service to v1.12.5, github.com/bborbe/time to v1.27.33, github.com/bborbe/validation to v1.5.16, github.com/onsi/ginkgo/v2 to v2.41.1, github.com/onsi/gomega to v1.47.7

## v0.11.5

- chore: update github.com/bborbe/errors to v1.7.3, github.com/bborbe/http to v1.29.1, github.com/bborbe/log to v1.7.12, github.com/bborbe/metrics to v0.6.18, github.com/bborbe/run to v1.13.2, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.4, github.com/bborbe/time to v1.27.32, github.com/bborbe/validation to v1.5.14

## v0.11.4

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/http to v1.29.0, github.com/bborbe/log to v1.7.11, github.com/bborbe/metrics to v0.6.16, github.com/bborbe/run to v1.13.1, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/bborbe/time to v1.27.31, github.com/bborbe/validation to v1.5.13, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.11.3

- chore: update github.com/bborbe/errors to v1.7.1, github.com/bborbe/http to v1.28.2, github.com/bborbe/log to v1.7.10, github.com/bborbe/metrics to v0.6.15, github.com/bborbe/run to v1.13.0, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2, github.com/bborbe/time to v1.27.30, github.com/bborbe/validation to v1.5.12, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.11.2

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v0.11.1

- chore: remove 22 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)

## v0.11.0

- feat: add a `check-task-link` gate that fails a PR whose body carries no `Task: <task_identifier>` line, and install a pinned, checksum-verified Trivy release so `test` stops failing on the retired keyring helper

## v0.10.1

- chore: update Go to 1.27.4 and github.com/bborbe/errors to v1.6.7, github.com/bborbe/http to v1.26.34, github.com/bborbe/log to v1.7.9, github.com/bborbe/metrics to v0.6.12, github.com/bborbe/run to v1.11.12, github.com/bborbe/sentry to v1.10.8, github.com/bborbe/service to v1.11.4, github.com/bborbe/time to v1.27.28, github.com/bborbe/validation to v1.5.10

## v0.10.0

- feat: `make build` resolves `BUILD_TARGET` from a bounded sun probe - sun when reachable, local docker as the fallback. An explicit `BUILD_TARGET` always wins, and the decision prints at parse time so it is visible under `make -n`

## v0.9.2

- chore: update github.com/bborbe/http to v1.26.33, github.com/bborbe/log to v1.7.8, github.com/bborbe/metrics to v0.6.10, github.com/bborbe/run to v1.11.10, github.com/bborbe/time to v1.27.26, github.com/bborbe/validation to v1.5.9, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.9.1

- chore: restate the do-not-merge contract in the gate workflow

## v0.9.0

- fix: split the cluster build arm's registry configuration into a base-image source and a push target. `DOCKER_REGISTRY` now names only the base-image source and is passed to the build Job as a build arg, while the new `PUSH_REGISTRY` names where the built image is published (default `docker.io`), so the published image is `docker.io/bborbe/hue`; the local arm is unchanged

## v0.8.1

- fix: keep the rootless BuildKit build container startable. `allowPrivilegeEscalation: false` and `capabilities.drop: ["ALL"]` on that container stop `rootlesskit` from installing its uid/gid map (`newuidmap: operation not permitted`), so every cluster build died at startup; both are removed and the reason is recorded in `hack/build-job.yaml`. Also hardened the clone path: the token is scoped to its origin host, deleted on the error path as well as the success path, and refused over a non-https URL; `REF` can no longer be read as a git option; and `__CONTEXT__` is listed in the template's token table

## v0.8.0

- feat: build the image on a Kubernetes cluster with `make build BUILD_TARGET=<cluster> REF=<sha> VERSION=<tag>`, keeping the default local arm unchanged. `hack/build-cluster.sh`, `hack/cluster-alias.sh` and `hack/build-job.yaml` are vendored from `bborbe/agent-task-executor`
- fix: the cluster arm guards `apply` as well as `upload` and `clean`. `make buca BUILD_TARGET=<cluster>` pushed `docker.io/bborbe/hue:<VERSION>` and then applied `k8s/hue-deploy.yaml`, which renders the image from `k8s.env`'s `DOCKER_REGISTRY` and the exported `BRANCH` — a different registry and a different tag from the one just built, so the deploy would have pulled an image this run never produced
- fix: the cluster arm publishes to `docker.io/bborbe/hue`, not to the private mirror this repository defaults to. `DOCKER_REGISTRY` defaults to `docker.prod.nuke.benjamin-borbe.de:443` and `IMAGE` to the bare `hue`, so pinning only one half would either push to a registry the Job has no credential for or publish under `library/hue` rather than the `bborbe` account. `CLUSTER_DOCKER_REGISTRY` and `CLUSTER_IMAGE` carry both halves, and the local arm is untouched
- fix: the Dockerfile builds in module mode instead of `-mod=vendor`. `vendor/` is gitignored, so a bare clone — which is what the cluster Job builds — has none and a vendor-mode build fails there. With no explicit flag Go still uses `vendor/` locally, so the local arm is unchanged

## v0.7.8

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/http to v1.26.32, github.com/bborbe/log to v1.7.6, github.com/bborbe/metrics to v0.6.9, github.com/bborbe/run to v1.11.9, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2, github.com/bborbe/time to v1.27.25, github.com/bborbe/validation to v1.5.8

## v0.7.7

- chore: update github.com/bborbe/errors to v1.6.5, github.com/bborbe/http to v1.26.31, github.com/bborbe/log to v1.7.5, github.com/bborbe/run to v1.11.5, github.com/bborbe/sentry to v1.10.6, github.com/bborbe/service to v1.11.1, github.com/bborbe/time to v1.27.18, github.com/bborbe/validation to v1.5.6

## v0.7.6

- chore: update github.com/bborbe/metrics to v0.6.8

## v0.7.5

- chore: update Go to 1.27.3 and github.com/bborbe/sentry to v1.10.5, github.com/bborbe/time to v1.27.17

## v0.7.4

- chore: update github.com/bborbe/http to v1.26.30, github.com/bborbe/log to v1.7.4, github.com/bborbe/metrics to v0.6.7, github.com/bborbe/run to v1.11.2, github.com/bborbe/sentry to v1.10.4, github.com/bborbe/service to v1.11.0, github.com/bborbe/validation to v1.5.5

## v0.7.3

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v0.7.2

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.3, github.com/bborbe/http to v1.26.27, github.com/bborbe/log to v1.7.3, github.com/bborbe/metrics to v0.6.6, github.com/bborbe/sentry to v1.10.3, github.com/bborbe/time to v1.27.16, github.com/onsi/ginkgo/v2 to v2.33.1, github.com/prometheus/client_golang to v1.25.0

## v0.7.1

- chore: update github.com/bborbe/log to v1.7.1, github.com/bborbe/run to v1.11.0, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.14, github.com/bborbe/validation to v1.5.2, github.com/onsi/ginkgo/v2 to v2.33.0, github.com/onsi/gomega to v1.44.0

## v0.7.0

- feat: Add `DRY_RUN` env var / `-dry-run` CLI flag that makes the checks runner log each unsatisfied check's intended action at Info level instead of calling `Apply`, so the controller can run against a real bridge without changing any light. Defaults to `false`; `k8s/hue-deploy.yaml` pins it to `"false"` so production behavior is unchanged.

## v0.6.0

- refactor: Rename the light-slice sort adapter `pkg.Lights` → `pkg.LightList` and the check aggregator `check.Checks` → `check.CheckList` per the `list-type-name` convention (call-sites, tests, and counterfeiter mocks updated); swap `pkg.TimeOfDay.Validate` to `github.com/bborbe/validation` (`validation.All`/`Name`/`NotNil`) with added contract tests

## v0.5.0

- refactor: Migrate all hue Go code from the deprecated `github.com/golang/glog` logger to stdlib `log/slog` with explicit intent-based levels (Info for operator-facing output, Debug for state/heartbeat detail, Warn for failures) and structured key-value attributes
- refactor: Remove the three unconditional per-cycle heartbeat log lines (checks-cron "all checks applied" / "sleep for", time-of-day "next trigger in")
- fix: Stop logging the bridge `User` API key and the `%+v` whole-discovery dump; bridge-discovery lines now log count / ID / Host only
- feat: Install a default text-to-stderr slog handler per binary — controller default level Debug (matches the LOGLEVEL=2 deployment), the list-lights / turnon-light / turnoff-light CLIs default Info
- refactor: Convert the /setloglevel/{level} endpoint from the glog-typed log.NewSetLoglevelHandler to a validated slog LevelVar setter (0 → Info, ≥1 → Debug, invalid input → 400, 5-minute auto-reset)
- refactor: Gate the checks-cron failure warning behind a github.com/bborbe/log time sampler (at most once per 10 minutes), threaded through the factory from main.go; tests use DefaultSamplerFactory
- refactor: Aggregate the list-lights per-light detail into a single post-loop emission instead of one log call per light

## v0.4.4

- chore: update github.com/bborbe/errors to v1.6.1, github.com/bborbe/http to v1.26.26, github.com/bborbe/metrics to v0.6.3, github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.13, github.com/bborbe/time to v1.27.14

## v0.4.3

- chore: update Go to 1.27.1

## v0.4.2

- chore: Pin every counterfeiter `//go:generate` directive to `v6.12.2` in the five `*_suite_test.go` files, matching `tools.env`'s `COUNTERFEITER_VERSION`
- chore: Disable VCS build-info stamping (`-buildvcs=false`) in the `gexec.Build` calls of the five binary-compile smoke tests


## v0.4.1

- test: Add counterfeiter fakes for the `CheckCreator`, `ChecksRunner`, and `BridgesProvider` interfaces to `mocks/`, closing the interface-definition → test-coverage gap flagged by code review

## v0.4.0

- feat: Add `SunriseSunsetProvider` interface + `NewSunriseSunsetProvider` concrete capability in `pkg/`, wrapping `kelvins/sunrisesunset` with the pre-refactor coordinates (lat 50.1, lon 8.1, UTC offset 0) for constructor injection into the checks layer
- refactor: Inject the pre-resolved `Europe/Berlin` `*time.Location` and `pkg.SunriseSunsetProvider` into `check.NewCheckCreator` via the constructor, stripping direct `time.LoadLocation` and `sunrisesunset` calls from `pkg/check` business logic; `main.go` now resolves the location once at the composition root
- refactor: Inject the shared `libtime.CurrentDateTimeGetter` clock into `check.NewChecksRunner` via the constructor for DI parity with `check.NewCheckCreator`; `pkg/factory` threads the same clock instance to both, so the whole checks path shares one clock constructed once in `main.go`
- test: Add parity test `pkg/check/checks-parity_test.go` proving the injected `check.NewCheckCreator` path renders a byte-for-byte identical 9-check schedule (sunrise/sunset + per-check on/off state) to the pre-refactor reference computation, swept at a summer and a winter fixed instant × both `summerMode` values

## v0.3.2

- chore: update github.com/bborbe/metrics to v0.6.1, github.com/bborbe/run to v1.10.2

## v0.3.1

- chore: update github.com/bborbe/errors to v1.6.0, github.com/bborbe/http to v1.26.25, github.com/bborbe/log to v1.6.25, github.com/bborbe/metrics to v0.6.0, github.com/bborbe/run to v1.10.1, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10, github.com/bborbe/time to v1.27.11, github.com/onsi/gomega to v1.43.0

## v0.3.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs
- feat: Give "Jana Aqua Light" its own dedicated light window (on 12:30, off 22:30 Europe/Berlin) instead of sharing the aquarium window, fixed regardless of `SUMMER_MODE`. All other aquarium schedules (Aquarium Licht, Aquarium Rack, Aquarium CO2, Garnelen Licht 1/2, Artemia Licht, Aquarium Skimmer, Jana Aqua Skimmer) unchanged.

## v0.2.10

- chore: update github.com/bborbe/errors to v1.5.20, github.com/bborbe/http to v1.26.24, github.com/bborbe/log to v1.6.24, github.com/bborbe/metrics to v0.5.15, github.com/bborbe/run to v1.9.37, github.com/bborbe/sentry to v1.9.27, github.com/bborbe/service to v1.10.9, github.com/bborbe/time to v1.27.10

## v0.2.9

- chore: update Go to 1.27.0

## v0.2.8

- exclude no-fix docker/containerd advisories in checker config (GO-2026-4883/4887/5064/5338/5622/5932 v1 no-fix)
## v0.2.7

- chore: Ensure Go 1.27 tooling compatibility — run `gofmt -w` last in the `format` target (after golines so its wrapping is normalized), bump golangci-lint to v2.13.1 (staticcheck buildir panic fix) and errcheck to v1.20.0 (missing-types fix)

## v0.2.6

- chore: update bborbe module dependencies — `http` v1.26.20 -> v1.26.21, `run` v1.9.34 -> v1.9.35, `time` v1.27.8 -> v1.27.9, plus transitive `collection` v1.20.21, `kv` v1.21.10, `math` v1.3.19, `parse` v1.10.20

## v0.2.5

- update Go to 1.26.6 and update dependencies (clears GO-2026-6179, GO-2026-6180, GO-2026-5026, GO-2026-5972, GO-2026-6089, GO-2026-6090, GO-2026-6218)

## v0.2.4

- fix: inject libtime.CurrentDateTimeGetter into CheckCreator so the generated schedule is deterministic and testable
- test: assert the aquarium window differs between summer and winter mode at a fixed instant, replacing a bare length check
- fix: construct the clock in main.go and inject it through CreateCheckController rather than creating it inside the factory

## v0.2.3

- Bump bborbe/* deps (errors, http, log, metrics, run, sentry, service, time) and prometheus/client_golang
- Repoint Docker registry from docker.quant to docker.prod.nuke
- Remove docker-quant image pull secret and its k8s manifest

## v0.2.2

- Bump bborbe/errors, http, log, metrics, run, sentry, service, time deps
- Bump indirect deps: argument, collection, kv, math, parse

## v0.2.1

- chore: update bborbe dependencies (errors, http, log, metrics, run, sentry, service, time, ginkgo/gomega + indirects) to latest
- fix: bump Go 1.26.4 → 1.26.5 (go.mod + Dockerfile) to clear stdlib GO-2026-5856
- fix: bump golang.org/x/text v0.38.0 → v0.39.0 to clear CVE-2026-56852 (Trivy)

## v0.2.0

- feat: Add `HUE_SUMMER_MODE` env var / `-summer-mode` CLI flag toggling the aquarium light schedule between the standard daytime window (10:00-20:00, default) and the evening-only window (20:00-23:00) for sustained-heat conditions. Defaults to `false` so existing deploys behave identically; flip to `"true"` in `k8s/hue-deploy.yaml` to activate the summer window. Cascades through the shared `aquariumLightOnHour` / `aquariumLightOffhour` variables — covers Aquarium Licht, Aquarium Rack, Aquarium CO2, Garnelen Licht 1/2, Jana Aqua Light. Artemia, Skimmer, CO2 base, Jana Aqua Skimmer schedules unaffected.
- Restore aquarium light schedule to daytime window (10:00-20:00) — revert temporary heat-wave override from 607c454

## v0.1.0

- feat: Add canonical `build_info` Prometheus gauge — wire `BUILD_GIT_VERSION` / `BUILD_GIT_COMMIT` / `BUILD_DATE` build-args (already passed by Makefile) through `Dockerfile` (ARG → OCI labels + ENV) into `main.go` (3 new fields + `libmetrics.NewBuildInfoMetrics().SetBuildInfo(...)`). Enables `count by (version) (build_info)` Prometheus query across the fleet + populates OCI image labels. Matches go-skeleton / recurring-task-creator / kafka-topic-reader.
- refactor: Extract inline `/lights` handler from `main.go` into `pkg/handler/list-lights.go` + `factory.CreateListLightsHandler`. Per [HTTP Handler Refactoring Guide](https://github.com/bborbe/coding-guidelines/blob/master/docs/go-http-handler-refactoring-guide.md): handlers belong in `pkg/handler/`, factory wires them. Side effect: the cache layer in `BridgesProvider` (`NewBridgeProviderCache`) was being thrown away every request because the provider was rebuilt inline; the refactor builds it once at server-creation time and shares it across requests.
- feat: Add `/status` JSON endpoint exposing `{"on": [...names...], "off": [...names...]}` for at-a-glance fleet view across the bridge's lights. Sorted name lists for stable output.
- chore: Right-size k8s resources — live steady-state is 2m CPU / 26Mi RAM; limits `1000m`/`1000Mi` were 500×/38× headroom (effectively no limit). New: request `20m`/`100Mi`, limit `200m`/`256Mi`. Frees ~100Mi reservation back to the node, keeps generous safety margin (100× CPU / 10× RAM at limit).
- docs: Add `LICENSE` (BSD-2-Clause) and `## License` section in `README.md` — public-repo paperwork that was missing since the visibility flip.
- fix: Sanitize `/` in `BRANCH` for the Docker image tag (`tr '/' '-'`). Docker tags reject `/` in the tag component, so `make build` on a feature branch like `chore/build-info-pattern` produced `invalid reference format`. Caught only by running the Dev-Guide-mandated `make build` canary before flipping PR #6 ready. Matches sibling pattern (recurring-task-creator, dark-factory).

## v0.0.4

- fix: `export BRANCH` in main Makefile so the `k8s/Makefile apply` bash subshell can substitute `{{"BRANCH" | env}}` in `hue-deploy.yaml`. Without this, `make buca` produced `image: docker.quant.benjamin-borbe.de:443/hue:` (empty tag) and the pod failed with `InvalidImageName`.

## v0.0.3

- fix: Tag Docker image with `$(BRANCH)` instead of `$(VERSION)` so it matches `k8s/hue-deploy.yaml` (`image: bborbe/hue:{{BRANCH}}`) and keel.sh auto-roll. Regression from kafka-topic-reader template; sibling services (backup etc.) use `$(BRANCH)` for keel-driven deploys.
- fix: `k8s/Makefile apply` now uses the `kubectlquant` wrapper instead of `kubectl --context=$$CLUSTER_CONTEXT`. `quant` is the wrapper alias, not a kubeconfig context name, so the old form failed with `error: context "quant" does not exist`. Matches sibling pattern (backup uses `kubectlhell`).
- chore: Switch Docker registry from `docker.io/bborbe/hue` to the private `docker.quant.benjamin-borbe.de:443/hue` (matches `recurring-task-creator` pattern). Push image stays internal, pulls are colocated with the quant cluster, no public registry bloat for an internal infra service.
- fix: Add `imagePullSecrets: docker-quant` to the Deployment + `k8s/hue-docker-secret.yaml` (`kubernetes.io/dockerconfigjson` Secret using `DOCKER_REGISTRY_KEY` via teamvault). Without these, the pod would fail with `ImagePullBackOff` against the private registry. Matches `recurring-task-creator`.

## v0.0.2

- chore: Modernize Makefile to canonical bborbe pattern (`tools.env`, overridable `VULNCHECK_IGNORE`, panic-safe vulncheck, osv-scanner, trivy)
- chore: Bump golang.org/x/net v0.43.0 → v0.56.0 (CVE fixes: GO-2026-4440, GO-2026-4441, GO-2026-4918, GO-2026-5025..5030)
- chore: Bump golang.org/x/sys v0.35.0 → v0.46.0 (GO-2026-5024)
- chore: Drop tools.go in favor of pinned `@VERSION` invocations from `tools.env`
- test: Gate `-race` behind `ENABLE_RACE` to avoid cmd/* gexec SIGSEGV flakes
- chore: Add .golangci.yml, .osv-scanner.toml, .trivyignore for new check targets
- fix: Correct `CLUSTER_CONTEXT=fire` → `quant` in k8s/k8s.env (matches actual deploy target `hue.quant.benjamin-borbe.de`)
- docs: Add CLAUDE.md with dark-factory workflow, architecture map, and key design decisions
- chore: Remove leftover `fix` Makefile target inherited from kafka-topic-reader template (`go get @latest` is non-reproducible; `updater go` handles dep bumps)

## v0.0.1

- Initial Version
