![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=for-the-badge&logo=Apache%20Airflow&logoColor=white)
![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)


## I. Tools
* AWS (S3, EC2)
* Docker
* Python
* Apache Airflow
* GCP (GCS, BigQuery)
* Ubuntu


## II. Objective 
Get local environment, linux server, and cloud services set up, while testing out some of the codebase you can directly pull from the `orangutan-stem` repo. This will give you exposure to some cloud services in AWS and GCP, and show how frameworks such as Apache Airflow will be used in future activities.

## III. Local environment setup
To get started, be sure to install python, docker (+ docker compose), and git. If you install docker on a windows, linux, or MacOS machine, it should already include docker compose.

### Python

Install python >=3.7 on your local machine. Note, the docker image in this activity uses a different version of python than its most recent stable version release.

3.11.4 is probably the best version to install as of 6/21/23

**Be sure to select the appropriate version for your operating system**

[Python Installer Download Site](https://www.python.org/downloads/)


To verify python was properly installed, open terminal/command line/powershell and run,

`python3 --version` (Mac OS/Linux)

`python --version` (Windows OS)

### Docker

To verify you have docker,

`docker --version`

To verify you have docker-compose,

`docker-compose --version`

A command you can test on your terminal/command line/windows powershell is,

`docker ps`

This will show what containers, and how many containers are running on your machine.


### VS Code

In the youtube video, I will be using VS (Visual Studio) Code. This is a free open-source development editor. Note, this is not a traditional IDE (integrated development environment) such as PyCharm, but it is very popular amongst developers. With all of the extensions VS Code offers, it works very similarly to a traditional IDE.


### git

Go to the [git-scm](https://git-scm.com/downloads) website and install the appropriate version for your operating system.

To check the install worked successfully, open terminal/command line/powershell and run,

`git -v`

Once you have python, docker, vscode, and git installed, you should be good to go!


## Clone the codebase and run docker container

You will want to make a directory on your machine to easily access the projects you clone from git, or create yourself. Create a directory somewhere on your machine. You can accomplish this with terminal/command line/powershell by writing,

`mkdir orangutan_stem_projects`

Change your current working directory to the new one just created with,

`cd orangutan_stem_projects` 

Once you are in the new directory, you will clone the codebase with the following command on terminal/command line/powershell,

`git clone https://github.com/mikestack15/orangutan-stem.git`

If this is your first time using the git cli, you may be prompted for some authentication/permissions in order to successfully clone the codebase.

Once the codebase is cloned, change directories into the airflow folder

`cd orangutan-stem/airflow`

Once you are in the airflow directory, you will see a yaml file called, 'docker-compose.yaml'

Run the following command to start the container,

`docker-compose up`

![](https://github.com/mikestack15/orangutan-stem/blob/main/docs/wiki_pics/airflow_docker_compose_up.png)




There are a lot of ways to set up airflow. Virtual environments, custom machine setup, kubernetes, cloud hosted (GCP-Cloud Composer, AWS-MWAA) and docker just to name the most popular. My preferred approach is with a docker container. It's simple, portable, and can work very well in production-grade enterprise applications. In this demo, I will show how to run it on your local machine, and on a server (AWS EC2)



## Accessing the airflow webserver

If you go to [localhost:8080](http://localhost:8080/home), you will see the login screen for the airflow webserver. With the current yaml file cloned from the orangutan-stem repository, you will be able to log in with 

`username: airflow`

`password: airflow`

Once you are logged in, you will see a red banner stating that one of the dag's in the dagbag is broken. This is okay, it is indicating that we need to set up a declared variable in the dag. To do this, go to the top ribbon, under Admin > Variables.

On the Variables page, create a new variable by clicking the blue box with a plus-sign in it. Be sure to name the key, 'open_weather_api_key', and put your Open Weather Map API key you were given as the val. To create an Open Weather Map API key, see [the Requirements Wiki](https://github.com/mikestack15/orangutan-stem/wiki/Requirements#iv-open-weather-map-api).

Once you have the variable set up, the red error banner will disappear, and you will see a dag called, 'extract_open_weather_data_to_lake'

You can click this dag, and attempt running it, however, it will fail on the second task since you have not configured the aws connection to write out the data retrieved from the open weather map api to s3.

## Setting up Connections

You will need to set up three connections for this extract_open_weather_data_to_lake DAG to run successfully:

* 'aws_default' // Connection Type: 'Amazon Web Services' // Requires AWS account/access keys/S3 buckets setup
* 'bigquery_default' // Connection Type: 'Google Cloud' // Requires GCP Account/BigQuery enabled/scopes listed enabled
* 'google_cloud_default' // Connection Type: 'Google Cloud' // Requires GCP Account/Cloud Storage setup/scopes listed enabled

Once all of these connections are setup, and your open weather map api key is properly activated, the DAG should run end-to-end!


## Setting up this build on EC2 Server with Docker Traefik, Route 53, and Elastic IP

If you navigate through the `orangutan-stem` codebase, you will see that there are several .yml/.yaml files in various directories. Based on where and how we run docker compose, we can utilize it to setup




## Airflow CLI in docker container

Open up another terminal/powershell/command line prompt, and run,

`cd orangutan-stem-projects/orangutan-stem/airflow`

`docker-compose run airflow-cli bash`





