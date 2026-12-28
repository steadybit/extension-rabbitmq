# Changelog

## Unreleased

- feat(chart): optional NetworkPolicy that only admits the Steadybit agent to the extension port (`networkPolicy.create` or `global.networkPolicy.create`, off by default)

## v1.1.16

### Dependency updates

- github.com/cenkalti/backoff/v5 v5.0.3 (removed)
- github.com/klauspost/compress v1.20.5 → v1.21.0
- github.com/steadybit/action-kit/go/action_kit_test v1.4.18 → v1.4.19
- github.com/steadybit/extension-kit v1.13.4 → v1.13.6
- go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.72.0 → v0.73.0
- go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc v1.47.0 → v1.48.0
- go.opentelemetry.io/proto/otlp v1.11.1 → v1.12.0
- golang.org/x/sys v0.50.0 → v0.51.0
- google.golang.org/genproto/* v0.0.0-20261202194610-22e8acf14972 → v0.0.0-20261208174415-ec42e8b014cb (2 modules)

## v1.1.15

### Dependency updates

- github.com/steadybit/action-kit/go/action_kit_test v1.4.17 → v1.4.18
- github.com/steadybit/discovery-kit/go/discovery_kit_api v1.8.0 → v1.9.0
- golang.org/x/net v0.63.0 → v0.64.0
- k8s.io/api v0.37.2 → v0.37.3
- k8s.io/apimachinery v0.37.2 → v0.37.3
- k8s.io/client-go v0.37.2 → v0.37.3
- k8s.io/streaming v0.37.2 → v0.37.3

## v1.1.14

- fix: the publish actions are named "Publish messages per second", "Publish total messages", "Publish messages to exchange per second" and "Publish total messages to exchange", so the rate and the total are easier to tell apart
- fix: check and publish action descriptions name the related actions by their labels in double quotes
- fix: the deprecation message and the queue limit error name the "Publish to exchange" actions by their exact labels
- fix: texts quote values and labels with double quotes instead of single quotes
- fix: prefill query labels name what the query is filled with, without a leading "By" (e.g. "Prefill query with: Node name")
- fix: sentence case for all user-visible labels, following the [wording guide](https://github.com/steadybit/extension-kit/blob/main/docs/wording.md)

### Dependency updates

- alpine 3.24 → 3.25
- github.com/cenkalti/backoff/v7 v7.0.3 (added)
- github.com/ebitengine/purego v0.11.2 (added)
- github.com/elastic/go-sysinfo v1.15.5 → v1.16.0
- github.com/getkin/kin-openapi v0.153.0 → v0.154.0
- github.com/grpc-ecosystem/grpc-gateway/v2 v2.31.0 → v2.34.0
- github.com/steadybit/action-kit/go/action_kit_sdk v1.4.3 → v1.4.4
- github.com/steadybit/discovery-kit/go/discovery_kit_sdk v1.6.0 → v1.6.1
- github.com/steadybit/extension-kit v1.13.2 → v1.13.4
- go.opentelemetry.io/auto/sdk v1.2.1 → v1.2.2
- go.opentelemetry.io/otel/* v1.47.0 → v1.48.0 (7 modules)
- go.yaml.in/yaml/v3 v3.0.5 → v3.0.6
- golang.org/x/exp v0.0.0-20260908205506-85c1c2202aba → v0.0.0-20261113113407-e3970619a1a4
- golang.org/x/net v0.62.0 → v0.63.0
- golang.org/x/term v0.47.0 → v0.48.0
- google.golang.org/genproto/* v0.0.0-20260928230214-8a89bd6388cc → v0.0.0-20261202194610-22e8acf14972 (2 modules)
- google.golang.org/grpc v1.84.0 → v1.85.0

## v1.1.13

- chore(deps): bump extension-kit to v1.13.1 and discovery-kit SDK to v1.5.1
- chore(deps): update action_kit_sdk to v1.4.3 and discovery_kit_sdk to v1.5.2
- chore(deps): update discovery_kit_sdk to v1.5.3
- chore(deps): update discovery_kit_sdk to v1.6.0
- chore: stop passing the unused token to ghcr-cleanup (#79)
- ci: run the two e2e suites in parallel jobs, outside the audit (#80)
- fix: targets no longer disappear while the extension runs its first discovery after a restart. Until that discovery has finished, the extension tells the agent that it is not ready yet instead of reporting no targets, and the agent keeps the targets it already had. Needs [agent 2.5.1](https://changelog.steadybit.com/#agent-2.5.1) or later.

## v1.1.12

- chore(deps): bump github.com/KimMachineGun/automemlimit
- chore(deps): bump github.com/rabbitmq/amqp091-go from 1.16.0 to 1.17.0
- chore(deps): bump the steadybit group with 2 updates
- chore: remove invalid artifacthub.io/images annotation
- ci: CLA check with a GitHub App token (#72)
- ci: restart test environments without the deployer token (#75)
- ci: stop passing unused secrets to the shared workflow (#74)

## v1.1.11

- chore(deps): bump the steadybit group with 2 updates

## v1.1.10

- chore(deps): bump golang.org/x/net to v0.62.0
- feat: RabbitMQ checks show Fail early with the other check settings; the publish actions group their parameters into "Message Content", "Routing" and "Publisher Behavior" (a few parameters slightly reordered)
- feat: group the parameters of the publish actions
- feat: show Fail early with the other check settings

## v1.1.9

- chore(deps): bump action_kit_test to v1.4.13 (#66)
- chore(deps): bump github.com/KimMachineGun/automemlimit
- chore(deps): bump github.com/rabbitmq/amqp091-go from 1.15.0 to 1.16.0
- feat: support RabbitMQ with self-signed certificates (#65)

## v1.1.8

- chore(deps): bump github.com/michaelklishin/rabbit-hole/v3
- fix: render publish message body as a textarea (#62)

## v1.1.7

- chore(deps): bump golang.org/x/net to v0.61.0

## v1.1.6

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test

## v1.1.5

- Add OpenTelemetry tracing support
- Update dependencies

## v1.1.4

- chore(deps): bump github.com/KimMachineGun/automemlimit from 0.7.5 to 1.0.0

## v1.1.3

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- fix: keep the publish duration as an integer number of seconds
- fix: keep the publish duration as an integer number of seconds (#56)
- fix: publish duration is a duration parameter, and e2e covers the actions (#55)

## v1.1.2

- chore(deps): bump github.com/rabbitmq/amqp091-go from 1.13.0 to 1.14.0
- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_test
- chore(deps): bump github.com/stretchr/testify from 1.11.1 to 1.12.1
- chore(deps): bump golang from 1.26-alpine to 1.27-alpine

## v1.1.1

- chore(deps): bump steadybit kits and drop Go patch pin (#49)
- chore: deprecate the exchange parameter of the queue publish attacks (#48)

## v1.1.1

- chore: deprecate the exchange parameter of the queue publish attacks — use the Publish to Exchange actions to publish via an exchange, or recreate the step if no exchange is needed. The parameter keeps working; saved experiments are unaffected.

## v1.1.0

- feat: discover RabbitMQ exchanges as targets (excluding the default exchange, `amq.*` built-ins and internal exchanges)
- feat: fetch exchanges paged and column-filtered so brokers with thousands of exchanges are discovered in bounded chunks
- feat: new attacks "Publish to Exchange (# of Messages)" and "Publish to Exchange (Messages / s)" — delivery is determined by the exchange type and its bindings; unroutable messages count as failures
- feat: fail the prepare step of the queue publish attacks when the exchange parameter is set and more than 10 queue targets publish to the same exchange and routing key, preventing accidental load amplification
- fix: reject numberOfMessages = 0 at prepare instead of completing instantly with a confusing 0% success rate
- fix: wait for in-flight publish confirmations when an attack stops, so the success-rate verdict no longer misses the last message's confirm (e.g. 119/120 on a fully successful run)
- fix: log a warning when the cluster name cannot be resolved during discovery instead of silently reporting an empty `rabbitmq.cluster.name`

## v1.0.21

- feat: support filtering targets out of discovery
- fix: emit the node check metric immediately on Start (#42)
- fix: emit the queue backlog metric immediately on Start (#43)

## v1.0.20

- chore(deps): update dependencies

## v1.0.19

- chore(deps): bump github.com/rabbitmq/amqp091-go from 1.12.0 to 1.13.0

## v1.0.18

- Add a "Fail early" option to the node check and the queue backlog check. When enabled, the check fails as soon as a deviating event is observed (node check: a deviating change; queue backlog check: the backlog exceeding the threshold), instead of waiting for the end of the step. The node check defaults to fail-early (matching its previous "All the time" behavior); the queue backlog check defaults to fail-at-end (matching its previous behavior). The node check option only affects the "All the time" mode.
- chore(deps): bump go to 1.26.5 (#39)
- ci: skip build on .trivyignore.yml-only changes [skip ci]
- feat(checks): add fail early option (#38)
- refactor: register extension index via exthttp.RegisterRevisionedHandler (#40)

## v1.0.17

- Merge pull request #32 from steadybit/feat/add-claude-workflows
- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_sdk
- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_sdk
- chore(deps): bump github.com/steadybit/event-kit/go/event_kit_api
- chore(deps): bump github.com/steadybit/extension-kit
- chore: silence SonarQube finding on secrets: inherit in Claude workflows
- fix: guard the publish attack's jobs channel against being closed twice when stop runs concurrently/twice, which could panic the extension
- fix: prevent double-close panic on the publish jobs channel (#33)

## v1.0.16

- chore(deps): bump github.com/rabbitmq/amqp091-go from 1.11.0 to 1.12.0
- chore(deps): bump github.com/steadybit/extension-kit
- chore(deps): bump golang.org/x/net to v0.55.0 (CVE-2026-39821) (#27)

## v1.0.15

- chore(deps): bump alpine from 3.23 to 3.24

## v1.0.14

- chore: update to go 1.26.4
- feat: add weekly auto patch-release workflow

## v1.0.13

- Support discovery group attribute via `STEADYBIT_EXTENSION_DISCOVERY_GROUP` env var (or `discovery.group` Helm value) — when set, the extension adds `steadybit.group=<value>` to every discovered target
- Update dependencies

## v1.0.12

- Bump Go to 1.26.3
- Update dependencies
- Improved action descriptions

## v1.0.11

- Bump Go to 1.25.9
- Support if-none-match for the extension list endpoint
- Update dependencies

## v1.0.10

- fix: prevent deadlock in publish stop when AMQP workers die
- fix: prevent send on closed channel panic and reduce queue discovery overhead
- fix: less details in logs when workers are involved
- Update alpine packages in Docker image to address CVEs
- Update dependencies

## v1.0.7

- Update dependencies

## v1.0.6

- Update dependencies

## v1.0.5

- Update dependencies

## v1.0.4

## v1.0.3

- Update dependencies

## v1.0.2

## v1.0.1

## v1.0.0

 - Initial release
