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

Mac OS

`python3 --version`

Windows OS

`python --version`


### Docker

To verify you have docker,

`docker --version`

To verify you have docker-compose,

`docker-compose --version`

A command you can test on your terminal/command line/windows powershell is,

`docker ps`

This will show what containers, and how many containers are running on your machine.


### VS Code

In the youtube video, I will be using VS (Visual Studio) Code. This is a free open-source development editor. Note, this is not a traditional IDE (integrated development environment) such as PyCharm, but it is very popular amongst developers.


### git




Once you have docker and git installed, you should be good to go!


