# Repository layout 
* [mctools/dgcode](https://github.com/mctools/dgcode) - DGCode Framework (main repository)
* [mctools/dgcode_actions](https://github.com/mctools/dgcode_actions) - Repository for DGCode related GitHub workflows and actions
* [mctools/dgcode_val](https://github.com/mctools/dgcode_val) - Repository for the DGCode Framework's validation packages
* [ess-dg/dgcode_projects](https://github.com/ess-dg/dgcode_projects) - Repository of public user projects
* [dgcode/dgcode_private_projects](https://git.esss.dk/dgcode/dgcode_private_projects) - GitLab Repository of private user projects

# GitHub Actions

## Overview and layout
In order to keep the GitHub Actions related development separated from development of the framework, most of the GitHub CI code is kept in the _mctools/dgcode_actions_ repository.
In addition, short GitHub workflow files are placed in the _.github/workflows/_ folder of the other GitHub repositories (_mctools/dgcode, mctools/dgcode_val, ess-dg/dgcode_projects_), that all [(re)use](https://docs.github.com/en/actions/using-workflows/reusing-workflows) the main `run_tests.yml` workflow from the _mctools/dgcode_actions_ repository with different inputs.
Note that running a workflow is always evaluated using only the caller's context. Meaning that the short workflow files will use the caches, repository secrets, and GitHub Runner time (which is free for public repositories) of their respective repositories, despite the fact that they are simply reusing the run_tests.yml workflow from the dgcode_actions repository.

TODO: list the workflow files and what they do
TODO: mention that the run_tests.yml workflow uses the setup action in the dgcode_actions to setup and build framework (which uses the installGeant4 action from the dgcode_actions)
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
- _mctools/dgcode_actions_ - the _run_tests_ workflow is run with the main branch of the framework, and the main branch of the _dgcode_val_ repo, for 'all' software setups
- _ess-dg/dgcode_projects_ - the test workflow is run with the default settings (fmwk main branch, _dgcode_projects_ main branch)

There are no scheduled workflow runs in:
- _mctools/dgcode_val_ (this could change in the future)
- _dgcode/dgcode_private_projects_ 

Note that it is planned to increase the frequency of the private projects repo testing workflow in _mctools/dgcode_. [#19](https://github.com/mctools/dgcode/issues/19)

### Manual triggering of workflow runs (_workflow_dispatch_ event)
Manually triggering a workflow from a repositories 'Actions' tab makes it possible to provide inputs to a workflow. Although it is possible manually to trigger all workflows mentioned before, the only one really meant to be trigger this way - and hence the only one with input options - is the `run_tests.yml` in _dgcode_actions_. The other workflows have the manual triggering option for testing the workflows themselves. 

Input options for `run_tests.yml` allows:
- contolling the repositories to use:
   - _dgcode-branch_ - Framework branch to use
   - _pkg-repo_ - Package repository (one from: _mctools/dgcode_val_, _ess-dg/dgcode_projects_, _dgcode/dgcode_private_projects_)
   - _pkg-repo-branch_ - Package repository branch
- selecting the software setups to use (chosing either a single setup, or a set of setups with inclusive and exclusive filter options):
  - _setup-choice_ - Software setup(s) to use
  - _include-filter-any_ - Setup filter - include if it has ANY of the keywords (comma separated)
  - _include-filter-all_ - Setup filter - include if it has ALL of the keywords (comma separated)
  - _exclude-filters-any_ - Setup filter - exclude if it has ANY of the keywords (comma separated)
- establishing live ssh connection to the github runners encountering problems (using tmate):
  - _manual-debugging_ - Launch manual debugging tmate session on failure
- skipping steps in the workflow:
  - _without-geant4_ - Do not install Geant4
  - _skip-tests_ - Skip running the tests

#### Debugging with tmate (live ssh connection to GitHub Runners)

The [Debugging with tmate](https://github.com/marketplace/actions/debugging-with-tmate) GitHub action allows connecting to a GitHub runner through ssh or a web sell. 

Currently, this option is only available by manaully triggering the `run_tests` workflow from the dgcode_actions repo ([link](https://github.com/mctools/dgcode_actions/actions/workflows/run_tests.yml)), and checking the `Launch manual debugging tmate session on failure` input option. As the name suggests, the tmate session will only be launched if there is a failure in one of the following steps: 'Setup and build framework', 'Build Validation packages' or 'Run tests'. [#15](https://github.com/mctools/dgcode/issues/15)

Steps to follow:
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
- "_GitHub will remove any cache entries that have not been accessed in over **7 days**_".
- "_There is no limit on the number of caches you can store, but the total size of all caches in a repository is limited to **10 GB**._"