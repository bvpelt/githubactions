# Githubactions

course: https://youtu.be/Tz7FsunBbfQ?si=lZegUnmq35B4ywfA&t=4080


See https://www.youtube.com/watch?v=Tz7FsunBbfQ

Additional information on https://www.exampro.co/actions cheat sheets, practice exams, flash cards.

documentation available on:
- [general](https://docs.github.com/en)
- [actions](https://docs.github.com/en/actions)
- [workflows](https://docs.github.com/en/actions/how-tos/write-workflows)
- [events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)

*Objectives*
- creating CI/CD or build pipelines
- writing yaml
- creating custom github actions
- configuring workflow environments 
- securely passing data to workflows

The course is divided into 4 seperate areas
- domain 1: author and maintain workflows
- domain 2: consume workers
- domain 3: author and maintain actors
- domain 4: github actions for the enterprise

## Introduction
What is github actions?

Github actions is a CI/CD pipeline directly integrated with your github repository.

Github actions allows to automate:
- running test suites
- building images
- compiling static sites 
- deploying code to servers
- and more...

The github actions workflow risides within your project in a folder .github/workflow.

Workflows are activated by a specific event.

Afer running a github action this is shown in github action history.

There are a number of example github workflow actions at https://github.com/actions/starter-workflows 

Event triggers to run github actions example: push to repo, there are 35+ event triggers.
examples:
- push, trigger an action on any push to the repository
- pull, run action when pull requests are opened, updated or merged
- issues, execute actions based on issue activities like creation or labeling
- releases, automate workflow when a new release is published
- scheduled events, schedule actions to run at specific times
- manual triggers, allow manual triggering of actions through the github gui


To follow the course fork https://github.com/ExamProCo/Github-Examples


In the actions tab see picture the current known workflows are created

![picture](./image/github-actions-01.png)


Create a new workflow by pressing button `New workflow` and select from Automation the Greetings github action.

This creates a file \{project directory\}/.github/workflows/greetings.yml.

With content:

```yml
name: Greetings

on: [pull_request_target, issues]

jobs:
  greeting:
    runs-on: ubuntu-latest
    permissions:
      issues: write
      pull-requests: write
    steps:
    - uses: actions/first-interaction@v1
      with:
        repo-token: ${{ secrets.GITHUB_TOKEN }}
        issue-message: "Message that will be displayed on users' first issue"
        pr-message: "Message that will be displayed on users' first pull request"

```

The first-interaction is part of github and can be found at: https://github.com/actions/first-interaction. This means you can create your own github actions, based on these templates.

In the example the action is defined onder steps/uses with name actions/first-interaction@v1 and with is used to pass information.

## Workflows

A workflow is a configurable automated proces that will run one or more jobs. Workflows are defined by a yaml file which is checked in to your repository.

Workflow triggers are events that cause the workflow to run:
- events that occur in your workflow repository
- events that occur outside of github and trigger a repository_dispatch event on github
- scheduled times
- manual

A repository can contain multiple workflows.

The workflow is identified by the name property inside the workflow, or the name of the workflow yaml file.

### Workflow components

Github Action Workflow components:
- actions: reusable tasks that perform a specific job within a workflow
- workflows: automated processes defined in the repository that coordinate one or more jobs triggered by events or on a schedule
- jobs: groups of steps that execute on the same runner, typically running in parallel, unless configured otherwise
- steps: individual tasks within a job that run commands or actions sequentially
- runs: instances of workflow execution triggered by events, representing the complete run-through of a workflow
- runners: servers that host the environment where the jobs are executed, available as github-hosted or selfhosted options
- marketplace: a platform to find and share reusable actions, enhancing workflow capabilities with community-developed tools

![components](./image/github-actions-02.png)

### Scheduled events

Schedule can use a [cron expression](https://www.cron.express/learn#cron-fields) to trigger a workflow at a specific time or day.

![cron-expression](./image/github-actions-03.png)

example for syntax of a scheduled event in a workflow

```yaml
on:
  schedule:
    - cron: '30 5 * * 1,3'
    - cron: '30 5 * * 2,4'

jobs:    
```

To build a cron-expression see https://crontab.guru/

[Scheduled events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)

### Single vs Multiple events

Example of a single event

```yaml
name: CI on Push

on:
  push:
    branches:
      - main

jobs:
```

Only a single event is defined on which this workflow should be triggered, the push event on the main branch.

Example of multiple events

```yaml
name: CI on Push

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
  release:
    types: [published, created]

jobs:
```

On any of these events: push, pull, release this workflow is activated.

### Manual Events

Manual events can be triggered using:
- the github ui
- the github cli
- the github rest api

Example using the github ui

```yaml
name: Scheduled Workflow

on:
  schedule:
    - cron: '*/10 * * * *'
  workflow_dispatch:

jobs:
  hello_world:
    runs-on: ubuntu-latest
    steps:
      - name: Echo current time
        run: echo "The current server time is $(date)"

```

The workflow_dispatch trigger produces a 'Run workflow' button in the git actions screen

![github actions](./image/github-actions-04.png)

Example using the github cli. Prerequisit is that gh is installed and authorized.

```bash
$ gh repo set-default
This command sets the default remote repository to use when querying the
GitHub API for the locally cloned repository.

gh uses the default repository for things like:

 - viewing and creating pull requests
 - viewing and creating issues
 - viewing and creating releases
 - working with GitHub Actions
 - adding repository and environment secrets

? Which repository should be the default? bvpelt/Github-Examples
✓ Set bvpelt/Github-Examples as the default repository for the current directory
bvpelt@uranus:~/Develop/Github-Examples$ gh workflow run scheduled.yml 
✓ Created workflow_dispatch event for scheduled.yml at main

To see runs for this workflow, try: gh run list --workflow=scheduled.yml

$ gh run list --workflow=scheduled.yml
STATUS  TITLE               WORKFLOW            BRANCH  EVENT              ID           ELAPSED  AGE                 
✓       Scheduled Workflow  Scheduled Workflow  main    workflow_dispatch  47398529444  7s       about 1 minute ago
✓       Scheduled Workflow  Scheduled Workflow  main    workflow_dispatch  47396409084  8s       about 13 minutes ago
✓       Scheduled Workflow  Scheduled Workflow  main    schedule           47301275804  8s       about 9 hours ago

```

To add fields as parameters to a workflow use the -f option. 

Example:

```bash
gh workflow run greet.yml -f name=mona -f greeting=hello -F data=@myfile.txt
```

*Using codespaces*

To setup github code spaces (see picture)

![setup github code spaces](./image/github-actions-05.png)

*From Github codespaces*
- Open github code spaces
- Copy ./github-actions/templates/manual.yml to .github/workfows `cp ./github-actions/templates/manual.yml .github/workfows`
- Goto the directory where the datafile is `cd github-actions`

```bash

@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ gh workflow run manual.yml -f name=mona -f greeting=hello -F mydata
X No default remote repository has been set. To learn more about the default repository, run: gh repo set-default --help

please run `gh repo set-default` to select a default remote repository.
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ gh repo set-default
This command sets the default remote repository to use when querying the
GitHub API for the locally cloned repository.

gh uses the default repository for things like:

 - viewing and creating pull requests
 - viewing and creating issues
 - viewing and creating releases
 - working with GitHub Actions

### NOTE: gh does not use the default repository for managing repository and environment secrets.

? Which repository should be the default? bvpelt/Github-Examples
✓ Set bvpelt/Github-Examples as the default repository for the current directory
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ gh workflow run manual.yml -f name=mona -f greeting=hello -F data=@mydata
could not create workflow dispatch event: HTTP 403: Resource not accessible by integration (https://api.github.com/repos/bvpelt/Github-Examples/actions/workflows/441297245/dispatches)
```

Since this does not work, first create a specific GITHUB_TOKEN to run workflows using the account settings / developer settings

```bash
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ export GITHUB_TOKEN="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"
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ echo $GITHUB_TOKEN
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
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ gh workflow run manual.yml -f name=mona -f greeting=hello -F data=@mydata
✓ Created workflow_dispatch event for manual.yml at main
https://github.com/bvpelt/Github-Examples/actions/runs/47410823412

To see the created workflow run, try: gh run view 47410823412
To see runs for this workflow, try: gh run list --workflow="manual.yml"
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ gh run list --workflow="manual.yml"
STATUS  TITLE                       WORKFLOW                BRANCH  EVENT              ID           ELAPSED  AGE                  
✓       Manual Trigger with Params  Manual Trigger with...  main    workflow_dispatch  47410823412  12s      less than a minute...
✓       Manual Trigger with Params  Manual Trigger with...  main    workflow_dispatch  47407473554  7s       about 19 minutes ago
@bvpelt ➜ /workspaces/Github-Examples/github-actions (main) $ 
```

