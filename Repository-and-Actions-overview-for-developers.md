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
TODO: list the workflow files and what they do
TODO: short note about the difference between workflows and actions (+ reusable workflows (on: workflow_call))

## Workflow triggers
Github workflow runs can be triggered by multiple types of [events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows). Out of these, we currently use the following three:
- _push_ - commits pushed to the repositories 
- _schedule_ - perodical workflow runs
- _workflow_dispatch_ - manually triggering workflow runs

### Commits triggering workflow runs (_push_ event)

Pushing commits trigger workflow runs in:

- _mctools/dgcode_ - pushing commits to ANY branches trigger all 3 (val, pub, priv) workflow runs using the framework version from the respective branch, and packages from the main branch of the 3 repositories.
- _ess-dg/dgcode_projects_ - pushing commits to ANY branches trigger the workflow run using the dgcode_projects packages from the respective branch, and the framework from the main branch.
- _mctools/dgcode_val_ - pushing commits to ANY branches trigger the workflow run using the dgcode_val packages from the respective branch, and the framework from the main branch.

Pushing commits **don't** trigger workflow runs in:
- mctools/dgcode_actions (generally we want to trigger workflow runs by hand to provide inputs) 
- dgcode/dgcode_private_projects (there is no straightforward way to trigger GitHub workflow runs from GitLab)

### Scheduled triggering of workflow runs (_schedule_ event)
There are 2 purposes for having scheduled workflow runs: 
- testing the software frequently even if our code don't change, because the GitHub Actions, and the [Runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources) in particular are constantly changing
- keeping the caches alive as "_GitHub will [remove](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows#usage-limits-and-eviction-policy) any cache entries that have not been accessed in over 7 days._", in order to avoid long run times (especially due to the installation of Geant4 from scratch). Note that each repository has it own caches, so some redundancy is necessary.

Weekly workflow runs are scheduled at 23:30 every Sunday for all workflows in the main branch of following repositories:
- _mctools/dgcode_ - all 3 (val, pub, priv) workflows with default settings (fmwk main branch, pkg repo main branch)
- _mctools/dgcode_actions_ - the test workflow is run with the default settings
- _ess-dg/dgcode_projects_

There are no scheduled workflow runs in:
- mctools/dgcode_val (this could change in the future)
- dgcode/dgcode_private_projects 

- Private Projects testing. [#19](https://github.com/mctools/dgcode/issues/19)

### Manual triggering of workflow runs (_workflow_dispatch_ event)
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
