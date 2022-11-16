# Repository layout 
* [mctools/dgcode](https://github.com/mctools/dgcode) - DGCode Framework (main repository)
* [mctools/dgcode_actions](https://github.com/mctools/dgcode_actions) - Repository for DGCode related GitHub workflows and actions
* [mctools/dgcode_val](https://github.com/mctools/dgcode_val) - Repository for the DGCode Framework's validation packages
* [ess-dg/dgcode_projects](https://github.com/ess-dg/dgcode_projects) - Repository of public user projects
* [dgcode/dgcode_private_projects](https://git.esss.dk/dgcode/dgcode_private_projects) - GitLab Repository of private user projects

# GitHub Actions

## Overview and layout
TODO
- Separate repository for the GitHub Actions
- Short workflow files in other repositories to trigger certain workflows in the dgcode_actions repository ([reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows))
- Running a workflow is always evaluated using only the caller's context. (e.g., caches, secrets, GH Runner time)

TODO: short note about the difference between workflows and actions (+ reusable workflows (on: workflow_call))

## Workflow triggers
### Automated triggering
TODO
### Scheduled triggering
TODO

- Private Projects testing. [#19](https://github.com/mctools/dgcode/issues/19)

### Manual triggering (workflow_dispatch)
TODO: input options

- selecting dgcode framework branch. [#23](https://github.com/mctools/dgcode/issues/23)


#### Debugging with tmate (live ssh connection to GitHub Runners)

The [Debugging with tmate](https://github.com/marketplace/actions/debugging-with-tmate) GitHub action allows connecting to a GitHub runner through ssh or a web sell. 

Currently, this option is only available by manaully triggering the `run_validation_tests` workflow from the dgcode_actions repo ([link](https://github.com/mctools/dgcode_actions/actions/workflows/run_validation_tests.yml)), and checking the `Launch manual debugging tmate session on failure` input option. As the name suggests, the tmate session will only be launched if there is a failure in one of the following steps: 'Setup and build framework', 'Build Validation packages' or 'Run tests'. [#15](https://github.com/mctools/dgcode/issues/15)

Steps:
- dispatch the workflow manually
- wait until it stops at the 'Setup tmate session' step (right after the 'Run tests' step)
open the log of this step to find the ssh connection string or link to the web shell
- Don't forget to run:
```
. $GITHUB_WORKSPACE/dgdepfixerInstall/setup.sh
cd $GITHUB_WORKSPACE/projects
. bootstrap.sh
```

## Caches
TODO
