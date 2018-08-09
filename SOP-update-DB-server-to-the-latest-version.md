## Step 1 - Backup the postgres DB
* Connect to the DB server via ssh. 
* Shutdown Django & Postgres :
`docker-compose -f /path_to_deployment_location/production.yml down`
* Start only the Postgres drocker: `docker-compose -f /path_to_deployment_location/production.yml up -d postgres`
* Backup the DB: `docker-compose -f /path_to_deployment_location/production.yml exec postgres backup`
* Note the name of the backup, in case something goes bad you can restore that version.

## Step 2 - Deploy the new version
* Use the ansible playbook listed [here](https://github.com/neuropoly/sct_testing_management_ansible)

## Step 3 - Check the DB via the web-browser
* Check if all entries in DB have the correct values. If you see any anomalies you can do a restore of the DB"