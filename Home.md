# Workflow

An issue is created, it can be labeled with `feature` or `bug`.

## Issue created
The issue is now up for discussion, if the issue has to be resolved, a solution is discussed.
These discussions can be done in the thread at the issue page, or orally in the team. 

A small description of the solution **have to** be provided in the thread.


The issue can now be added to the backlog milestone og a planned milestone, by the project manager.


At some point the project manager will assign one or more developers to the issue. The assigned developers will be responsible to develop the solution described the the thread, it also up to them to coordinate how and when.



When the solution is ready to be developed, the project manager will create a branch from the `develop` branch, an provide a reference to the new branch. The project manager adds the label `in progress`, so the assigned developers know they can start developing at that branch.

The assigned developer always has the opportunity to create as many branches as they want from the branch provide for the issue.
But it is **only** the project manager who create and merge branches from and to the `master` and `develop` branches.


## In progress
When an issue is in progress the developers can always ask question in the thread doing the development. It is recommended to add the label `question`, and remove again when the question is resolved.


All commit messages is prefixed with the issue number, as follow: `#1 test commit ...`


If the developers is stocked and has stopped developing on the issue, they can add the lavel `blocked` to the issue. When the `blocked` label is on an issue the developers may not add commits to the issue. It is only the project manager which removes the `blocked` label again, and after that the developers can continue developing.


When the issue is done, the developers adds the label `done`.

Optional a pull request can be created otherwise the project manager will just merge the issue branch into `develop`.

After this, the project manager will remove the `in progress` and the issue will be closed. 