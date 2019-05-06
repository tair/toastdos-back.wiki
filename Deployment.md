Deploying GOAT is a relatively simple process. 

### Deploying changes

To create a new front end deployment location, edit the information the the s3Deploy jenkins job,

**you need to enter:**

Base URL of the back end api,

Orcid ID login Redirect URL (obtained from OrcidID site)

AWS API info including secret

S3 bucket url to deploy to



### Managing the Deployed Instances
Frontend code is deployed from a public s3 bucket and routed using AWS CloudFront That is because the frontend is served as "compiled" static files in production, CloudFront is used to handle angular's Router module and allow `yoursitesname/search` or other extensions to work

#### S3 and CloudFront configuration

s3 bucket that contains your static files needs to be public, 
the permission below will do this:

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::toastdos-staging/*"
        }
    ]
}
```

A Web Distribution on Cloudfront will handle CNAME and routing once a distribution is created it will work with any code in the linked s3 bucket.

**the main info that is needed to create a correct Cloudfront distribution is:**

the S3 bucket name with your static files this is the Origin Domain Name in the distribution,

Folder within the S3 bucket that your index.html is in (if applicable) this is the Path 

Lastly set the Default Root Object to index.html

Allow the distribution to use all rest operations (POST, GET, ect.)


### Systemd

The backend is managed as a service under systemd. The unit file for configuring how systemd managed is can be found at `/etc/systemd/user/toastdos-back.service`. If any of the production database variables need to be changed, edit them here.

You can restart the app manually with `sudo systemctl restart toastdos-back`.

Stop it with `sudo systemctl stop toastdos-back`.

Start it with `sudo systemctl start toastdos-back`.


## Database Setup and connection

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
