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