 # How to test the DB from a specific branch ? 

## 1. Switch to your development branch
1. If you want to do development use joplin with the user sct_testing_management_db.

2. Check the git status in the folder:  `~/devel/sct_testing_management/`, by running the command:
`git status`

3. Pick you branch:
`git checkout yourbranch`

## 2. Start the docker containers
1. Build the docker stack by executing:
`docker-compose -f ~/devel/sct_testing_management/local.yml build`

2. Migrate Django DB :
`docker-compose -f ~/devel/sct_testing_management/local.yml run --rm django python manage.py migrate`

3. To create Django superuser:
`docker-compose -f local.yml run --rm django python manage.py createsuperuser`

4. In order to start the webserver use the command: 
`docker-compose -f ~/devel/sct_testing_management/local.yml up -d`

## 3. Run tests from your machine

1. In your terminal run : 
`ssh -L 8100:joplin.neuro.polymtl.ca:8000 neuropoly_local@joplin.neuro.polymtl.ca`. Use the password for local neuropoly account. Do not close the terminal window.

2. In your web browser go to : [link](http://localhost:8100/admin/annotations/image/?). Use username: sct_test_user; passwd: management.
