This page provides a short overview of the continuous integration (CI) testing workflows of the DGCode-related repositories. At the end of the page, a short summary of the GitHub Actions terminology with useful links is also included.

# Overview 

DGCode-related repository layout: 
* [mctools/dgcode](https://github.com/mctools/dgcode) - DGCode Framework (main repository)
* [mctools/dgcode_actions](https://github.com/mctools/dgcode_actions) - Repository for DGCode-related GitHub workflows and actions
* [mctools/dgcode_val](https://github.com/mctools/dgcode_val) - Repository for the DGCode Framework's validation packages
* [ess-dg/dgcode_projects](https://github.com/ess-dg/dgcode_projects) - Repository of public user projects
* [dgcode/dgcode_private_projects](https://git.esss.dk/dgcode/dgcode_private_projects) - GitLab Repository of private user projects

In order to keep the development of DGCode-related GitHub workflows and actions separated from development of the framework, most of the GitHub CI workflow code is kept in the _mctools/dgcode_actions_ repository.
In addition, short GitHub workflow files are placed in the _.github/workflows/_ folder of the other GitHub repositories (_mctools/dgcode, mctools/dgcode_val, ess-dg/dgcode_projects_), that all [reuse](https://docs.github.com/en/actions/using-workflows/reusing-workflows) the main [run_tests](https://github.com/mctools/dgcode_actions/blob/main/.github/workflows/run_tests.yml) workflow from the _mctools/dgcode_actions_ repository, calling it with different inputs.

Note that running a workflow is always evaluated using only the caller's context. Meaning that the short workflow files will use the caches, repository secrets, and GitHub Runner time (which is [free for public repositories](https://docs.github.com/en/billing/managing-billing-for-github-actions/about-billing-for-github-actions)) of their respective repositories, despite the fact that they are simply reusing the run_tests.yml workflow from the dgcode_actions repository.

In essence, the [run_tests](https://github.com/mctools/dgcode_actions/blob/main/.github/workflows/run_tests.yml) workflow:
- Checks out the DGCode framework repository
- Checks out a project/package repository (such as dgcode_val, dgcode_projects or dgcode_private_projects)
- Builds the framework packages (after installing the software prerequisites and optional software like Geant4)
- Builds the packages from the project/package repository
- Invokes all DGCode tests to run (`dgbuild -at`)
- Publishes a report about the test results (and also uploads the resulting JUnit xml file as an artifact)

Depending on inputs or settings, the build&test process might be carried out simultaneously for multiple OS and software setups, and certain steps like installing Geant4 and running the tests might be omitted. 
**The input options makes this workflow a great tool for debugging, by [manually triggering the run_tests workflow from the dgcode_actions repo's 'Actions' tab](https://github.com/mctools/dgcode_actions/actions/workflows/run_tests.yml).**

It is worth mentioning that in order to break up the whole build and test process, the run_tests workflow uses the [setup](https://github.com/mctools/dgcode_actions/blob/main/.github/actions/setup/action.yml) action to setup and build framework, which then uses the [installGeant4](https://github.com/mctools/dgcode_actions/blob/main/.github/actions/installGeant4/action.yml) action, and some bash scripts in [.github/scripts](https://github.com/mctools/dgcode_actions/tree/main/.github/scripts) are also used during these steps.

# Workflow triggers
GitHub workflow runs can be triggered by multiple types of [events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows). Out of these, we currently use the following three:
- _push_ - commits pushed to the repositories 
- _schedule_ - periodical workflow runs
- _workflow_dispatch_ - manually triggering workflow runs

## Commits triggering workflow runs (_push_ event)

Pushing commits trigger workflow runs in:

- _mctools/dgcode_ - pushing commits to ANY branches trigger all 3 (val, pub, priv) workflow runs using the framework version from the respective branch, and packages from the main branch of the 3 repositories.
- _ess-dg/dgcode_projects_ - pushing commits to ANY branches trigger the workflow run using the dgcode_projects packages from the respective branch, and the framework from the main branch.
- _mctools/dgcode_val_ - pushing commits to ANY branches trigger the workflow run using the dgcode_val packages from the respective branch, and the framework from the main branch.

Pushing commits **don't** trigger workflow runs in:
- mctools/dgcode_actions (generally we want to trigger workflow runs by hand to provide inputs) 
- dgcode/dgcode_private_projects (there is no straightforward way to trigger GitHub workflow runs from GitLab)

## Scheduled triggering of workflow runs (_schedule_ event)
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

Note that it is planned to increase the frequency of the private projects repo testing workflow run in _mctools/dgcode_. [#19](https://github.com/mctools/dgcode/issues/19)

## Manual triggering of workflow runs (_workflow_dispatch_ event)
Manually triggering a workflow from a repositories 'Actions' tab makes it possible to provide inputs to a workflow. Although it is possible manually to trigger all workflows mentioned before, the only one really meant to be trigger this way - and hence the only one with input options - is the [**run_tests**](https://github.com/mctools/dgcode_actions/actions/workflows/run_tests.yml) in _dgcode_actions_. The other workflows have the manual triggering option for testing the workflows themselves. 

Input options for run_tests.yml allows:
- controlling the repositories to use:
   - _dgcode-branch_ - Framework branch to use
   - _pkg-repo_ - Package repository (one from: _mctools/dgcode_val_, _ess-dg/dgcode_projects_, _dgcode/dgcode_private_projects_)
   - _pkg-repo-branch_ - Package repository branch
- selecting the software setups to use (choosing either a single setup, or a set of setups with inclusive and exclusive filter options):
  - _setup-choice_ - Software setup(s) to use
  - _include-filter-any_ - Setup filter - include if it has ANY of the keywords (comma separated)
  - _include-filter-all_ - Setup filter - include if it has ALL of the keywords (comma separated)
  - _exclude-filters-any_ - Setup filter - exclude if it has ANY of the keywords (comma separated)
- establishing live ssh connection to the GitHub runners encountering problems (using tmate):
  - _manual-debugging_ - Launch manual debugging tmate session on failure
- skipping steps in the workflow:
  - _without-geant4_ - Do not install Geant4
  - _skip-tests_ - Skip running the tests

### Debugging with tmate (live ssh connection to GitHub Runners)

The [Debugging with tmate](https://github.com/marketplace/actions/debugging-with-tmate) GitHub action allows connecting to a GitHub runner through ssh or a web sell. 

Currently, this option is only available by [manually triggering the run_tests workflow from the dgcode_actions repo](https://github.com/mctools/dgcode_actions/actions/workflows/run_tests.yml), and checking the `Launch manual debugging tmate session on failure` input option. As the name suggests, the tmate session will only be launched if there is a failure in one of the following steps: 'Setup and build framework', 'Build Validation packages' or 'Run tests'. [#15](https://github.com/mctools/dgcode/issues/15)

Steps to follow:
- dispatch the workflow manually
- wait until it stops at the 'Setup tmate session' step (right after the 'Run tests' step)
open the log of this step to find the ssh connection string or link to the web shell
- Don't forget to run:
```
. $GITHUB_WORKSPACE/dgdepfixerInstall/setup.sh
cd $GITHUB_WORKSPACE/projects
export DGDEP_IGNOREBADSHEBANG=1
. bootstrap.sh
```

# GitHub Actions terminology summary with useful links
In short (from the [documentation](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)):
"_You can configure a GitHub Actions **workflow** to be triggered when an **event** occurs in your repository, such as a pull request being opened or an issue being created. Your workflow contains one or more **jobs** which can run in sequential order or in parallel. Each job will run inside its own virtual machine **runner**, or inside a container, and has one or more **steps** that either run a script that you define or run an **action**, which is a reusable extension that can simplify your workflow._"

- **[GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)** is a continuous integration and continuous delivery (CI/CD) platform that allows you to automate your build, test, and deployment pipeline.
- The **[events](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows)**, as the name suggests, are things that can happen in a repository (e.g, [push](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#push), [workflow_dispatch](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch), [schedule](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule)), but in this context only those are interesting, which can cause a workflow to run (trigger workflows).
- A **[workflow](https://docs.github.com/en/actions/using-workflows/about-workflows)** is series of instruction in .yml file that define what should happen in case is specific events. They define their own triggers (which events should trigger their run), and a series of tasks to do, broken into so-called jobs, which naturally run parallelly, except if they depend on each other (in which case the can run successively).
- A **[job](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idsteps)** is a sequence of tasks called _steps_ inside the workflow file, which are executed one after the other (no option to make them run parallelly). Each step is either a shell script that will be executed, or an _action_ that will be run. A step can pass information to a subsequent step by [step outputs](https://docs.github.com/en/actions/using-jobs/defining-outputs-for-jobs), and [environment variables](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#setting-an-environment-variable), but different jobs are executed by isolated _runners_, so communications between them is only facilitated by [job outputs](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idoutputs), and [artifacts](https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts).
- An **[action](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#actions)** is "_a custom application for the GitHub Actions platform that performs a complex but frequently repeated task_". It is practically a set of steps that accomplish a certain task (e.g., [checkout a repository](https://github.com/actions/checkout), [upload](https://github.com/actions/upload-artifact)/[download](https://github.com/actions/download-artifact) an artifact, use [cache](https://github.com/actions/cache)). It is supposed to help reduce the amount of repetitive code in workflow files. Users can either write their own actions, or find actions to use in the [GitHub Marketplace](https://github.com/marketplace?type=actions).
- A **[runner](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions#runners)** is "_a server that runs your workflows when they're triggered. Each runner can run a single job at a time. GitHub provides Ubuntu Linux, Microsoft Windows, and macOS runners_." Each _job_ is assigned to a certain 'fresh' runner, that is why communications between jobs is only facilitated by job outputs, and artifacts (as mentioned before). There is an option to submit a job to multiple different runners simultaneously using a [matrix strategy](https://docs.github.com/en/actions/using-jobs/using-a-matrix-for-your-jobs), making it possible to run tests for different software environments at the same time. Note that it would be possible to use [self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners), but we are only using [GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners). 

Further important keywords:
- **[Reusing workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)** allows to use workflows from other workflows, making it possible to avoid code duplication not only within a repository, but across multiple repositories as well.
- **[Caches](https://docs.github.com/en/actions/using-workflows/caching-dependencies-to-speed-up-workflows)** can be created and used for dependencies and other commonly reused files to make workflows faster and more efficient. Note that GitHub will remove any cache entries that haven't been accessed in over **7 days**, and that there is no limit on the number of caches you can store, but the total size of all caches in a repository is limited to **10 GB**.
- **[Expressions](https://docs.github.com/en/actions/learn-github-actions/expressions)** can be used to programmatically set environment variables in workflow files and access _contexts_. 
- **[Contexts](https://docs.github.com/en/actions/learn-github-actions/contexts)** are a way to access information about workflow runs, runner environments, jobs, and steps. Each context is an object that contains properties, which can be strings or other objects.
