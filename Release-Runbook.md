# Release Runbook

This monorepo has two primary output binaries: `wasmcloud` and `wash-cli`. Both of these binaries share common dependencies in libraries, located under `crates/`. When releasing new versions of `wasmcloud` and `wash-cli`, it can be difficult to look back at the changes in the repository to know exactly when to patch or minor bump a crate (major bumps will likely be rejected at PR unless we're prepared to update a crate with a major bump) and in what order to release new versions of crates.

This guide should serve as a runbook for maintainers who are preparing to release new patches or features to existing crates in this repo.

## cargo smart-release
We are experimenting [cargo smart-release](https://github.com/Byron/cargo-smart-release) as a tool to specify a crate to release and allow our usage of [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) and SeMVeR adherence to automatically bump, generate CHANGELOGs, and release all necessary crates. For now this process will be manually triggered and approved, though in the future a fully automated release should be possible with confidence in the workflow.

## Releasing a crate
Crates should be released by navigating to the [smart-release Actions](https://github.com/wasmCloud/wasmCloud/actions) pane, triggering the workflow with the `workflow_dispatch` and selecting the crate you wish to release.

More instructions to follow