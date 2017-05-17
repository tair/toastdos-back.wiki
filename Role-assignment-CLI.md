As of now, we have no GUI for adding / removing roles from users. Even with a GUI, we still need a way to specify a user as the initial admin. The `assign-roles` script gives us a way to do this.

Note: New users are automatically created with the "Researcher" role.

### Usage
`npm run assign-roles <add|remove> <Researcher|Curator|Admin> <user orcid ID>`

Examples:
- `npm run assign-roles add Curator "0000-0012-3456-7890"`
- `npm run assign-roles remove Researcher "0000-0012-3456-7890"`
