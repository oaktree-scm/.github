<p align="center">
  <img src="banner.svg" alt="Oak: source control, reviews, pipelines and releases. One server, built for people and agents." width="100%">
</p>

Oak keeps source code and everything around it: reviews, issues, pipelines, merge queues, releases and container images. It is one server program and one command, written in Rust, with its own storage and its own protocol. There is no web interface. Everything works from the command line, over an HTTP API, and as tools for AI agents.

## Start

[proof](https://github.com/oaktree-scm/proof#get-the-programs) builds all programs together and shows the first steps.

## Repositories

Each repository uses only those above it in this list.

| Repository | What is in it |
|---|---|
| [guard](https://github.com/oaktree-scm/guard) | Source rules and shared CI for every other repository |
| [core](https://github.com/oaktree-scm/core) | Cryptography and basic types |
| [storage](https://github.com/oaktree-scm/storage) | Object store, records and cluster |
| [engine](https://github.com/oaktree-scm/engine) | Trees, merging and virtual checkouts |
| [api](https://github.com/oaktree-scm/api) | The contract between Oak's programs |
| [iam](https://github.com/oaktree-scm/iam) | Identity, sign-in, roles and permits |
| [client](https://github.com/oaktree-scm/client) | The `oak` command, the client library and workspaces |
| [server](https://github.com/oaktree-scm/server) | `oak-server` and the platform inside it |
| [runner](https://github.com/oaktree-scm/runner) | `oak-runner` and the guest that isolates its jobs |
| [proof](https://github.com/oaktree-scm/proof) | All programs in one build, whole-system tests, benchmarks and signed releases |

## Status

Oak is **version 0.1 and has not been used in production**. Before you trust it with anything important, know that:

- it has had no outside security audit or cryptography review;
- it has been tested on one machine, including clusters whose servers are killed and frozen under load, but not across real data centers;
- storage formats may still change.

No license has been chosen yet, so the usual copyright rules apply.

Found a security problem? [Report it privately](https://github.com/oaktree-scm/.github/blob/main/SECURITY.md).
