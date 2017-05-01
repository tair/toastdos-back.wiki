### When to open a pull request

A pull request is opened when the developer (or developers) working on a single-minded task feel their change is complete and bug-free.

All code modifications should include evidence that the change does what the developer says it does. Usually this will be an automated test.

### Opening a pull request

The message of a pull request should have the phrase "Closes #X" in it, where "X" is the GitHub issue number that the pull request addresses. 

Zube uses this information to automatically move the issue card to the "Done" column when the pull request is merged. This is important to keep the development Kanban board up to date.

### Reviewing a pull request

All pull requests need to be reviewed by at least one developer who did not write any of the code for the task.

Reviewers should perform a static analysis of the code (aka read it over). Complicated stories that touch critical functionality may benefit from a more formal code review.  
The things reviews should look for include (but are not limited to):
- Style consistency
- Comment clarity and consistency
- Unclear code
- Security implications
- Code maintainability

Reviewers should also pull the branch to their local machine to verify all tests still pass. 

### Merging a pull request

The team should appoint a developer who "owns" the overall project. This user is the one who makes the final call on whether a pull request should be merged.

Pull requests should be merged from the GitHub pull request page. The merger should add "Closes #X" (where X is the task number, same as in the description) to the commit message for the merge. This will cause GitHub (and Zube) to reference the commit on the closed task, creating a more complete development history.