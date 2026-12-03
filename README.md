# Githubactions

course: https://youtu.be/Tz7FsunBbfQ?si=GdVtzjBmWrFBK8cV&t=1555


See https://www.youtube.com/watch?v=Tz7FsunBbfQ

Additional information on https://www.exampro.co/actions cheat sheets, practice exams, flash cards.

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

