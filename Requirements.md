## I. AWS Account

### Root vs IAM account

You will need to create a root user account in AWS. To accomplish this, follow the instructions in the links below.

[AWS Root User Creation](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html)

[Root User Creation Step-by-Step](https://repost.aws/knowledge-center/create-and-activate-aws-account)

Once you create a root user, you can create a designated IAM user with the appropriate permissions.

[Create AWS IAM User](https://www.techtarget.com/searchcloudcomputing/tutorial/Step-by-step-guide-on-how-to-create-an-IAM-user-in-AWS)

Once you have created a root user and IAM user in AWS (with AdminstratorAccess permissions), go to the Security Credentials tab, then under the Access Keys section, create an access key for the IAM user. This should provide two values, 'Access Key', and 'Secret Access Key'

When you generate the access keys, you will be able to download the credentials as a csv file.

Be sure to install the AWS CLI. MacOS and Windows have an installer package that makes it straight-forward.

[AWS CLI Install](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)

On a Linux machine, you can run,

`sudo apt install awscli`

Once you have aws cli installed on your local machine, run,

`aws configure`

This will prompt you for your Access Key and Secret Access Key, default region, and default output format. Once you have successfully set up the aws cli with `aws configure` you will be able to test it with some of the aws cli commands such as,

`aws s3 ls`

This will list all of the buckets you have in the s3 account that the access keys grant permissions to list.



## II. Google Workspace & GCP Account
Setting up service account with necessary permissions used in activities

## III. Docker and Docker Compose

1. Go to [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

* **Installing on Windows**: click install for windows, and run the installer. This will automatically put Docker Desktop on your machine (or searchable in windows home)

* **Installing on MacOS**: if using an M1/M2 chip, be sure to select 'Apple Chip'

* once installer finishes, docker desktop should be accessible on your machine (Search windows home, or look in launchpad on mac)

Installing on Ubuntu 22 Linux (AWS EC2)


Make sure the correct versions of Docker and Docker Compose are installed:

`docker --version`

`docker-compose --version`

## IV. Open Weather Map API

Note, the api keys take a few hours to start working (I've seen it take up to 12+ hours for api keys to start working upon account creation), and there are some api call limits set with the Open Weather Map API.

To retrieve API keys, you will need to create an account

[Create Open Weather Map Account](https://home.openweathermap.org/users/sign_in)

Once you have created an account, click your profile name at the top right (to the left of the 'Support' button), and click, "My API Keys"

On this page, you will be able to generate an API key that will be used in Activity 1.


## V. Raspberry Pi
* Raspberry Pi 3 or 4

> Amazon, MicroCenter, Facebook Marketplace

> ~$35-$110 USD in cost

* Arducam Camera

> Amazon, MicroCenter

> ~$10-$25 USD in cost

* microSD card reader

> BestBuy, Amazon, MicroCenter

> ~$10-$20 USD in cost

* MicroSD card

> BestBuy, Amazon, MicroCenter

> ~$10-$50 USD in cost


[Home](https://github.com/mikestack15/orangutan-stem/wiki)
