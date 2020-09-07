# Branching and PR Strategies
For each new issue, create a separate branch according to the Branch Naming Conventions below. Its corresponding PR should then be created by linking its Jira ticket name for issue tracking.

Please ensure that with each PR you **merge to `pre-master`**.

At the end of each sprint, the team will merge the latest release into `master` from the `pre-master` branch. As a rule of thumb, if you've finished this week's sprint tasks and would like to work ahead on next week's sprint, please hold off from merging to `pre-master` until *after* we merge the release so that we don't have to cherry-pick.

For each release merge, please follow the Release Naming Conventions. The release PR's also require 5 approvals so that the team can thoroughly ensure it has the best working version.

## Branch name: 
`feature/CPM-{issue number}-feature-name` OR `bug/CPM-{issue number}-bug-name` 

## PR name:
Use this name when merging from your own branch to `pre-master`:

`[CPM-{issue number}] PR title`

## Release PR name:
Use this name when merging from `pre-master` to `master`:

`[Version-{sprint number}] Summary of main goal of sprint`


