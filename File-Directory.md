Base Directory
* [toastdos-back](https://github.com/tair/toastdos-back/wiki/toastdos-back-Directory)  
    * app
    * bin
    * config
    * logs
    * migrations
    * node_modules
    * public
    * scripts
    * seeds
    * server-scripts
    * test
    * appspec.yml
    * database.sqlite3
    * jsdoc.json
    * knexfile.js
    * LICENSE
    * package.json
    * package-lock.json
    * README.md
* toastdos-front  
* resources  
    * ecomap
         * gaf-eco-mapping-derived.txt - list of stored mappings between gaf and eco, pulled from online
         * gaf-eco-mapping-derived.txt.old - cached list of stored mappings between gaf and eco, pulled from online
    * exports
        * otherAnnotations.json - file of addition annotation information that can be exported, created daily
        * reviewedGOPOAnnotations.gaf - file of annotations to be exported, created daily
        * (10 character long string of letters and numbers).gaf - temp file created to export search info, deleted regularly
    * obo
        * cache
            * eco.obo - temporary cache file of older information to compare against
            * go.obo - temporary cache file of older information to compare against
            * po.obo - temporary cache file of older information to compare against
        * eco.obo - most recent eco information pulled from online
        * go.obo - most recent go information pulled from online
        * po.obo - most recent po information pulled from online
    * aws_ses_config.json - provides access configuration data for the AWS Session
    * orcid_app_info.json - provides key information for Orcid authentication
    * orcid_public_info.json - provides authentication url for Orcid
    * privkey.pem - private key used for authentication
    * pubkey.pem - public key used for authentication