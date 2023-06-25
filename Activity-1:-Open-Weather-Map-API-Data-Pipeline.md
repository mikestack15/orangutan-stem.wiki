# Activity 1: Open Weather Map API Data Pipeline

## Tools
* AWS EC2
* Docker
* Apache Airflow
* AWS S3
* GCP GCS
* GCP BigQuery

## Objective 
Get local environment, linux server, and cloud services set up, while testing out some of the codebase you can directly pull from the `orangutan-stem` repo. This will give you exposure to some cloud services in AWS and GCP, and show how frameworks such as Apache Airflow, will be used in future activities.

## Local Environment setup
To get started, be sure to install python, docker (+ docker compose), and git. If you install docker on a windows, linux, or MacOS machine, it should already include docker compose.

### Python

Install python >=3.7 on your local machine. 

3.11.4 is probably the best version to install as of 6/21/23

**Mac OS (this link will start the install)**

[MacOS Python Installer](https://www.python.org/ftp/python/3.11.4/python-3.11.4-macos11.pkg)

**Windows OS (this link will also start the install)**

[Windows OS Python Installer](https://www.python.org/ftp/python/3.11.4/python-3.11.4-embed-arm64.zip)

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


## Clone the orangutan-stem codebase

You will want to make a directory on your machine to easily access the projects you clone from git, or create yourself. Create a directory somewhere on your machine. You can accomplish this with terminal/command line/powershell by writing,

`mkdir orangutan_stem_projects`

Change your current working directory to the new one just created with,

`cd orangutan_stem_projects` 

Once you are in the new directory, you will clone the codebase with the following command on terminal/command line/powershell,

`git clone https://github.com/mikestack15/orangutan-stem.git`

If this is your first time using the git cli, you may be prompted for some authentication/permissions in order to successfully clone the codebase.

Once the codebase is cloned, change directories into the airflow folder

`cd airflow`

Once you are in the airflow directory, you will see a yaml file called, 'docker-compose.yaml'

Run the following command to start the container,

`docker-compose up`

![](https://github.com/mikestack15/orangutan-stem/blob/main/docs/wiki_pics/airflow_docker_compose_up.png)




There are a lot of ways to set up airflow. Virtual environments, custom machine setup, kubernetes, cloud hosted (GCP-Cloud Composer, AWS-MWAA) and docker just to name the most popular. My preferred approach is with a docker container. It's simple, portable, and can work very well in production-grade enterprise applications. In this demo, I will show how to run it on your local machine, and on a server (AWS EC2)




## Airflow CLI in Docker container

Open up another terminal/powershell/command line prompt, and run,

`cd orangutan-stem-projects/orangutan-stem/airflow`

`docker-compose run airflow-cli bash`





