# Tracker
We are using Zube to track our project status and sprints. Zube hooks into GitHub issues, allowing community members to submit bug reports or enhancement requests that will automatically pop up in the development backlog for team review.  We hope that making this information public will increase community involvement with the tool.

[See Kanban board here](https://zube.io/tair/toastdos/w/workspace-1/kanban).

# Conventions

### Task creation
We use labels to differentiate between task types:
- Feature tasks are not given a label
- Issues with existing functionality get the 'bug' label
- Improvements to existing functionality get the 'enhancement' label

Additionally, 'bug' tasks are given a priority. We break down priority as follows:
- P1 - An issue that completely breaks a core workflow for production users.  
Examples:
  - [PostgreSQL improper values for bindings](https://github.com/tair/toastdos-back/issues/163) - This issue prevented submissions entirely.
- P2 - An issue that significant inconvenience to users or maintainers of the system, possibly preventing a less important workflow.  
Examples:
  - [Import script breaks in production if keyword or synonym name is too long](https://github.com/tair/toastdos-back/issues/119) - This issue only came up for a small number of terms, but it was preventing necessary data from being created.
  - [Crash can occur when attempting to validate gene, causes application crash](https://github.com/tair/toastdos-back/issues/155) - This was almost a P1. We marked it P2 because the issue only came up for a small subset of submissions.
- P3 - An issue in functionality that causes a minor inconvenience to users or maintainers of the system, but doesn't prevent any workflows.  
Examples:
  - [Winston logging errors at 'debug' level](https://github.com/tair/toastdos-back/issues/161) - Logging errors at the debug level makes it more difficult to search logs for them. This doesn't break anything, but it is annoying for maintenance.
  - [500 reporting internal error to client](https://github.com/tair/toastdos-back/issues/44) - Reporting the complete error stack trace to the client doesn't affect functionality in itself, but it is a security issue. If this had come up when the project was in production, this would probably have been a P2.
- P4 - The system does something it shouldn't do (or vice versa) that doesn't impact functionality.  
Examples:
  - [Submission creation endpoint doesn't explicitly check for "Researcher" role](https://github.com/tair/toastdos-back/issues/98) - Since any logged in user is considered a 'researcher', this issue didn't affect users' ability to create submissions. Still, it's more "correct" for the endpoint to explicitly check for the researcher role.
- P5 - Issues that don't impact functionality.  
No examples currently. Many of these end up being created with the 'enhancement' label instead.

