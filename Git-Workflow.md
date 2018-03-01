## Workflow
To make sure everything works as expected, please follow this rules:

* Clone both repositories locally and make sure develop is updated.
* Create a new issue, assign the person and the milestone (ask the PM if there's the need for adding a new one).
* Remember the issue number. (e.g. 12)
* Create a new branch from develop, adding #"issuenumber" at the end. (e.g. #12 This will move the issue to in progress)
* Keep working on your branch, committing and pushing as many times as you want.
* After you're done, pull develop and solve all conflicts.
* Run eslint/flow to make sure everything is okay.
* Fix all the fixable conflicts, if there are any, and commit/push.
* Open a pull request to develop, adding closes #"issuenumber" at the end of the description.
(eg. closes #12 This will move the issue to reviewing)
* Set someone as a reviewer.
* If the reviewer asks you to change something, change it and push it again to the same branch.
* If everything is fine, it will be merged and WaffleBot will close the issue.
* At first I will be the one who merges after reviewing the code myself as well.

## Commit naming convention
We will use SCM (Semantic Commit Messages):

* feat – In case of adding new features
* fix – Anything regarding fixing bugs/errors
* refactor – Anything involving refactoring the code
* style – Everything related to the style (CSS, SASS etc.)
* test – Anything involving tests (creating tests/testing)
* docs – Changes to documentation
* chore – Updating dependencies, updating build tasks and so on. Not related to the production code.

## Branches naming convention
No restrictions, but let's use all lower case letters and let's always add the sharp + issue number at the end.

### Good branch names:
`eslint-fix-environment-#23
login-page-#16
bugfix-user-schema-#43``
