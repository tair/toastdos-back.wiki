# Tracker
We are using Zube to track our project status and sprints. Zube hooks into GitHub issues, allowing community members to submit bug reports or enhancement requests that will automatically pop up in the development backlog for team review.  We hope that making this information public will increase community involvement with the tool.

[See Kanban board here](https://zube.io/tair/toastdos/w/workspace-1/kanban).

# Conventions

### Task creation
We use labels to differentiate between task types:
- Feature tasks are not given a label
- Issues with existing functionality get the 'bug' label
- Improvements to existing functionality get the 'enhancement' label

Examples of a 'bug' task include [Winston logging errors at 'debug' level](https://github.com/tair/toastdos-back/issues/161), [PostgreSQL improper values for bindings](https://github.com/tair/toastdos-back/issues/163), and [Submission creation endpoint doesn't explicitly check for "Researcher" role](https://github.com/tair/toastdos-back/issues/98). 

Additionally, 'bug' tasks are given a priority. We break down priority as follows:
- P1 - An issue that completely breaks a core workflow for production users  
Examples:
  - [PostgreSQL improper values for bindings](https://github.com/tair/toastdos-back/issues/163)
- P2 - An issue that significant inconvenience to users or maintainers of the system, possibly preventing a less important workflow
- P3 - An issue in functionality that causes a minor inconvenience to users or maintainers of the system, but doesn't prevent any workflows
- P4 - The system does something it shouldn't do (or vice versa) that doesn't impact functionality
- P5 - Issues that don't impact functionality

