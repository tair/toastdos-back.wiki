Deploying GOAT is a relatively simple process. GOAT is automatically deployed from the `development` branch to an AWS EC2 instance via Travis CI.

### Deploying changes
To deploy changes, merge into the `development` branch on either `toastdos-front` or `toastdos-back`, and the front-end or back-end will be deployed correspondingly.

[Travis CI](https://travis-ci.org/tair/) will run the tests/build as described in the `.travis.yml` files in each repository and will deploy to AWS if everything passed and it is on the `development` branch. For more information see the [Travis documentation](https://docs.travis-ci.com/user/for-beginners).

The AWS deployment happens in three stages.
1. The files necessary for deployment are uploaded by Travis to [AWS S3](https://aws.amazon.com/s3/).
1. Next, Travis initiates an [AWS CodeDeploy](https://aws.amazon.com/codedeploy/) deployment using the files deployed to the S3 bucket in the previous step.
1. From this point, CodeDeploy will automate the deployment on the AWS EC2 instance as defined in the `appspec.yml` file in the deployed repository.
   * Currently the only hook defined for each repository is the `after-install` script located in the `server-scripts` directory. 
   * Travis is configured to wait to receive the deployment status from CodeDeploy before considering the deployment complete. 
      * Note that a successful status from CodeDeploy only indicates that everything was run successfully, not necessarily that everything in the deployment completed correctly. To debug an issue should it arise, either trigger a new deployment with fixes or ssh into the EC2 instance to resolve the issue.

Information about the Travis builds can be quickly accessed by navigating to the Travis build tag on the README of each repository.

### Server Structure

If you SSH into the server you'll see a few files and directories in the `ec2-user` home directory. These are used as part of the deployment process. What they mean and their role in the deployments is explained here.

* **db_env_vars**
  * This is a text file that contains the values of the environment variables that the server reads from to connect to the database. The database is provided by the AWS RDS service. The host, port, user, and database name are defined here. If you want to manually run any scripts that touch the database, make sure you `source` this file to set the proper variables.
* **backend-deployment/**
  * This is where the backend is deployed, changing files in this directory may affect the backend instance currently running so use caution if you need to modify anything in this directory.
    * If you need to run scripts for the backend, this is where you run them from.
* **codedeploy-landingpad/**
  * This folder contains the drop locations for the files to deployed by CodeDeploy. The `after-install` scripts expect the deployment files to be in the corresponding directories for front and back.
  * **front/**
    * This is where the front-end files taken from S3 are placed by CodeDeploy.
  * **back/**
    * This is where the back-end files taken from S3 are placed by CodeDeploy.
* **resources/**
  * This folder contains the resource files (configuration, etc.) which persist across deployments.

### Managing the Deployed Instances

The frontend is built by Travis, and the resulting static files are copied to an nginx web root by the CodeDeploy `after-install` script. That is because the frontend is served as "compiled" static files in production.

#### Nginx configuration

The configuration for Nginx is located at `/etc/nginx/conf.d/toastdos.conf `. Here you'll see the configuration for both the static front and, and the proxy that handles request forwarding to the backend. If you're familiar with NGINX configuration this should be self explanatory, otherwise consult the [NGINX Docs](https://nginx.org/en/docs/) to learn what each of the configuration options is doing. In the current deployment api shouldn't have to touch these files, but that is where they are located should the need come up.

#### Systemd

The backend is managed as a service under systemd. The unit file for configuring how systemd managed is can be found at `/etc/systemd/user/toastdos-back.service`. If any of the production database variables need to be changed, edit them here.

You can restart the app manually with `sudo systemctl restart toastdos-back`.

Stop it with `sudo systemctl stop toastdos-back`.

Start it with `sudo systemctl start toastdos-back`.


-------------Ian's work so far----------

go to amazon RDS and create a new PostgreSQL

remember all the info you need to know:

    connection endpoint

    port number

    database name

    username

    password


to setup all the PostgreSQL db use the knex migration tools

in the home directory of the backend where the knexfile lives

`export NODE_ENV=production`

`export DBHOST=connection endpoint`

`export DBPORT=port number`

`export DBNAME=database name`

`export DBUSER=username`

`export DBPASSWORD=password`


then run

`npm install`

`npm run migrate`

`npm exec knex seed:run`

to populate the keywords section of the database manually run `app/services/obo_importer/cli.js`
