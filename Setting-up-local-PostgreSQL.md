PostgreSQL can be a little tricky to get up and running. We included a script to make this process as painless as possible, but there is still some manual configuration required.

### Installation
1. Install PostgreSQL with `sudo apt-get install postgresql`.
1. Run `./scripts/postgresql_local_setup.sh`. This adds a database and user for our system.
1. Follow the instructions for manual file editing that the script prints out when it's done.

### User Info
This setup adds a database named "toastdos_staging", and a user with name "toastdos" and password "vulpes". 
