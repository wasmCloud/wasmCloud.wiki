# Release Runbook

This monorepo has two primary output binaries: `wasmcloud` and `wash-cli`. Both of these binaries share common dependencies in libraries, located under `crates/`. When releasing new versions of `wasmcloud` and `wash-cli`, it can be difficult to look back at the changes in the repository to know exactly when to patch or minor bump a crate (major bumps will likely be rejected at PR unless we're prepared to update a crate with a major bump) and in what order to release new versions of crates.

This guide should serve as a runbook for maintainers who are preparing to release new patches or features to existing crates in this repo.

## cargo smart-release
We are experimenting [cargo smart-release](https://github.com/Byron/cargo-smart-release) as a tool to specify a crate to release and allow our usage of [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) and SeMVeR adherence to automatically bump, generate CHANGELOGs, and release all necessary crates. For now this process will be manually triggered and approved, though in the future a fully automated release should be possible with confidence in the workflow.

## Releasing a crate
Crates should be released by navigating to the [smart-release Actions](https://github.com/wasmCloud/wasmCloud/actions) pane, triggering the **wasmCloud** workflow with the `workflow_dispatch` and selecting the crate you wish to release.

![image](https://github.com/wasmCloud/wasmCloud/assets/12040685/cbf130bf-55d6-4f74-8fba-7faa44bdc900)

To release a crate, select it from the dropdown list and leave the `[ ] do-release` box empty. The action will calculate the required necessary changes, update the CHANGELOGs, and open a pull request which can be checked, approved, and merged. After merging that PR, run the action again but with the `[ ] do-release` box checked, which won't update CHANGELOG entries and will publish tags and crates that need to be published. Finally, `smart-release` will create a GitHub release for the desired crate including the full changelog.

To summarize:
1. Navigate to the [wasmcloud workflow](https://github.com/wasmCloud/wasmCloud/actions/workflows/wasmcloud.yml) and run the workflow manually, selecting the crate to release and leaving the box **unchecked**
1. Watch for the incoming PR, which should be created in 2-3 minutes
1. (Temporary) Checkout that branch, run a `git rebase HEAD~2 --signoff` to sign off the commit, and then `git push --force-with-lease` to sign off the smart-release commit
1. Validate that crates are properly being changed, CHANGELOGs are generated, and nothing is wrong (e.g. bumping control-interface to v2.0.0 for a backwards-compatible new feature)
1. Approve and merge the PR
1. Navigate to the [wasmcloud workflow](https://github.com/wasmCloud/wasmCloud/actions/workflows/wasmcloud.yml) and run the workflow manually, selecting the crate to release and **check** the box to trigger the release
1. Watch for your crates to release and tags to create

When releasing `wash-cli`, ensure you approve and merge the PRs in the [homebrew](https://github.com/wasmCloud/homebrew-wasmcloud) and [chocolatey](https://github.com/wasmCloud/chocolatey-wash) repositories. This might require signing off the commit in order to kick off the release actions.