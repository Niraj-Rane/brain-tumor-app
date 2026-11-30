# AWS Deployment -- AI-Based Automated Tumor Detection System

> **Deployment-focused project documentation**\
> This repository documents the AWS infrastructure and deployment work
> performed for an existing AI-based brain tumor detection application.
> The application/model was developed by another team member; my
> contribution focused on containerization, AWS deployment, database
> connectivity, object-storage integration, logging, and operational
> verification.

## 1. Project Overview

The application is a Flask-based web application for an AI-based
automated tumor detection workflow. It loads classification and
segmentation models and provides a web interface for submitting patient
information and MRI images.

The goal of this deployment was to host the existing application on AWS,
connect it to managed database and object-storage services, and
configure it to recover automatically after an EC2 reboot.

**Important scope note:** This is a deployment project, not a claim of
developing or training the machine-learning models.

## 2. Deployment Architecture

``` text
                         Users / Browser
                                |
                                | HTTP :80
                                v
                    +-----------------------+
                    |      AWS EC2          |
                    |   Ubuntu Linux        |
                    |                       |
                    |  Nginx Reverse Proxy  |
                    |          |            |
                    |          v            |
                    |  Gunicorn :5000       |
                    |          |            |
                    |          v            |
                    |  Flask Application   |
                    |    (Docker)           |
                    +----+-------------+----+
                         |             |
               MySQL :3306             | S3 API
                         |             |
                         v             v
                 +---------------+  +----------------+
                 | Amazon RDS    |  | Amazon S3      |
                 | MySQL         |  | MRI/object     |
                 |               |  | storage        |
                 +---------------+  +----------------+

                    Container logs
                          |
                          v
                 +------------------+
                 | Amazon CloudWatch|
                 | Logs             |
                 +------------------+
```

### Request flow

1.  A user accesses the application through the EC2 public endpoint over
    HTTP port `80`.
2.  Nginx accepts the request and reverse-proxies it to the application
    on `127.0.0.1:5000`.
3.  Gunicorn serves the Flask application inside the Docker container.
4.  The application connects to Amazon RDS for MySQL data.
5.  S3 integration is configured in the application to store uploaded
    MRI files.
6.  Docker container logs are forwarded to Amazon CloudWatch Logs
    through the `awslogs` logging driver.

## 3. Technology Stack

  Area                   Technology / AWS service
  ---------------------- -----------------------------------------------
  Application            Python, Flask
  Application server     Gunicorn
  Containerization       Docker
  Operating system       Ubuntu Linux
  Reverse proxy          Nginx
  Compute                Amazon EC2 (`t3.small`)
  Relational database    Amazon RDS for MySQL
  Object storage         Amazon S3
  Container logging      Amazon CloudWatch Logs
  Instance permissions   AWS IAM role
  Container registry     Amazon ECR repository created for the project
  AWS region             Asia Pacific (Mumbai) -- `ap-south-1`

## 4. Deployment Work Performed

### 4.1 EC2 provisioning and server setup

-   Provisioned an Ubuntu EC2 instance in the Mumbai AWS region.
-   Connected to the instance over SSH.
-   Installed and configured Docker.
-   Transferred the existing application source to the EC2 instance.
-   Prepared the application environment and container build context.
-   Used environment variables for runtime configuration rather than
    embedding database credentials in source code.

### 4.2 Docker containerization

-   Prepared a Dockerfile and `.dockerignore`.
-   Installed the Python dependencies required by the application.
-   Added `boto3` for AWS S3 integration.
-   Added Gunicorn as the production WSGI application server.
-   Built the production image as `brain-tumor-app:prod`.
-   Ran the application in a Docker container named `brain-tumor-app`.
-   Configured the container with a restart policy of `unless-stopped`.

Example of the production container command (environment file and bucket
name are supplied on the server and are intentionally not included
here):

``` bash
docker run -d \
  --name brain-tumor-app \
  --env-file ~/project256/app.env \
  -p 5000:5000 \
  -e S3_BUCKET="<your-s3-bucket-name>" \
  --log-driver=awslogs \
  --log-opt awslogs-region=ap-south-1 \
  --log-opt awslogs-group=/brain-tumor-app \
  --log-opt awslogs-create-group=false \
  brain-tumor-app:prod
```

The container listens on port `5000`. Public access to this port was
removed from the EC2 security group; Nginx is the public HTTP entry
point.

### 4.3 Amazon RDS -- MySQL

-   Created an Amazon RDS for MySQL database in `ap-south-1`.
-   Kept the database private rather than exposing MySQL directly to the
    internet.
-   Configured network access from the EC2 application tier to the RDS
    security group on TCP port `3306`.
-   Imported the existing SQL schema into the RDS database.
-   Configured the Flask application to read database connection
    settings from environment variables:
    -   `DB_HOST`
    -   `DB_USER`
    -   `DB_PASSWORD`
    -   `DB_NAME`
-   Verified application-to-database connectivity.
-   Created a test patient through the application and verified that the
    patient record was present in RDS.

**Validation achieved:** A patient record was successfully inserted and
checked in RDS. This verified the browser → Flask/Docker → MySQL
connector → RDS database path.

### 4.4 Amazon S3 -- object storage integration

-   Created an S3 bucket in the Mumbai region.
-   Kept S3 Block Public Access enabled.
-   Configured an EC2 IAM role for application access to the bucket.
-   Added the `boto3` dependency to the application image.
-   Added application code to upload locally saved MRI files to S3 under
    a patient-specific key prefix.
-   Passed the bucket name to the container through the `S3_BUCKET`
    environment variable.
-   Verified that the EC2 instance could access/list the bucket using
    its IAM role.

The application retains a local upload directory because the existing
inference pipeline expects local files. The S3 upload code is intended
to store a copy of those files in object storage.

**Testing limitation:** The end-to-end MRI upload, inference, and
result-storage workflow was not fully validated because a compatible MRI
test image was not available during deployment verification. Therefore,
this README does not claim a successful real MRI-to-S3-to-prediction
test.

### 4.5 IAM -- EC2 role and least-privilege access

-   Created and attached an IAM role to the EC2 instance.
-   Granted the role the S3 bucket/object permissions needed by the
    application.
-   Added permissions for writing container logs to the configured
    CloudWatch log group.
-   Added ECR permissions during the registry setup.
-   Used the EC2 instance role for AWS CLI/SDK access instead of placing
    long-lived AWS access keys on the server.

The application does not require `aws configure` credentials on the EC2
instance when using the attached instance role.

### 4.6 CloudWatch Logs

-   Created the `/brain-tumor-app` log group in `ap-south-1`.
-   Configured Docker to use the `awslogs` logging driver.
-   Set the log group and region in the container's logging options.
-   Verified that a log stream appeared in CloudWatch and contained
    Gunicorn startup messages.

The EC2 role was configured for log-stream creation and log-event
publishing. The role was not given `DescribeLogStreams` permission; log
inspection was performed in the AWS Console.

### 4.7 Gunicorn and Nginx reverse proxy

-   Changed the production container startup command to run Gunicorn
    rather than Flask's development server.
-   Configured Gunicorn to bind to `0.0.0.0:5000`.
-   Installed and configured Nginx on the EC2 host.
-   Configured Nginx to proxy incoming HTTP requests to
    `http://127.0.0.1:5000`.
-   Enabled the Nginx service at system startup.
-   Removed the default Nginx site after resolving a conflicting server
    configuration.
-   Updated the EC2 security group to allow public HTTP on port `80`.
-   Removed the public inbound rule for application port `5000`.

### 4.8 Automatic restart and reboot validation

The deployment was tested by rebooting the EC2 instance.

After reconnecting over SSH, the following were verified:

-   Docker automatically started the application container.
-   The `brain-tumor-app` container was running with the production
    image.
-   Nginx was `enabled` and `active (running)`.
-   Nginx returned `HTTP/1.1 200 OK` when tested locally.
-   The public application page loaded successfully in a browser after
    reboot.
-   Gunicorn startup messages were visible in container logs and
    CloudWatch.

This validated automatic recovery of the web application and reverse
proxy after an EC2 reboot.

## 5. Useful Operational Commands

Run these commands on the EC2 instance.

### Check the application container

``` bash
docker ps
docker inspect brain-tumor-app
docker logs --tail 50 brain-tumor-app
```

### Check Nginx

``` bash
sudo systemctl status nginx --no-pager
sudo nginx -t
sudo systemctl reload nginx
```

### Test the local reverse proxy

``` bash
curl -I http://127.0.0.1
```

Expected response includes:

``` text
HTTP/1.1 200 OK
Server: nginx
```

### Check the EC2 instance role's S3 access

``` bash
aws s3 ls s3://<your-s3-bucket-name> --region ap-south-1
```

### Rebuild the production image after an application change

``` bash
cd ~/project256
docker build -t brain-tumor-app:prod .
```

For a safe update, first plan a rollback path and confirm the new image
starts correctly before removing the previous working image/container.

## 6. Security and Configuration Notes

-   Do not commit `app.env`, database passwords, Flask secret keys, AWS
    credentials, private keys, or other secrets to source control.
-   Keep the RDS database private and restrict port `3306` to the
    application security group.
-   Keep S3 Block Public Access enabled unless a reviewed requirement
    explicitly calls for public access.
-   Use an EC2 IAM role rather than static AWS access keys on the
    instance.
-   Keep application port `5000` unavailable to the public internet;
    route web traffic through Nginx on port `80`.
-   Use a strong, randomly generated `FLASK_SECRET_KEY` supplied through
    the environment.
-   Review IAM policies periodically and grant only the actions and
    resources required.
-   The current public endpoint is HTTP. HTTPS was not configured
    because a domain name was not available for this deployment.

## 7. Current Status and Known Limitations

  -----------------------------------------------------------------------
  Component / workflow                Status
  ----------------------------------- -----------------------------------
  EC2 Ubuntu host                     Deployed

  Docker production container         Running

  Gunicorn application server         Running

  Nginx reverse proxy                 Configured and enabled

  RDS MySQL connectivity              Verified

  Test patient insert and database    Verified
  verification                        

  S3 bucket and EC2 role access       Verified

  Application S3 upload code          Added; end-to-end MRI upload not
                                      verified

  CloudWatch container logging        Verified

  Automatic restart after EC2 reboot  Verified

  Public browser access through Nginx Verified

  HTTPS / custom domain               Not configured

  MRI inference and result            Not verified
  persistence with a real test image  

  Final production image synchronized Not confirmed
  to ECR                              
  -----------------------------------------------------------------------

## 8. Deployment Outcome

The existing Flask/AI application was deployed to AWS using an
EC2-hosted Docker container, Gunicorn, and Nginx. The application was
connected to a private Amazon RDS MySQL database, S3 access was
configured through an EC2 IAM role, and container logs were integrated
with CloudWatch. A reboot test confirmed that Docker and Nginx restart
automatically and that the application becomes reachable again.

This deployment demonstrates practical experience with:

-   Linux server administration and SSH
-   AWS EC2, IAM, security groups, RDS, S3, ECR, and CloudWatch
-   Docker image creation and container lifecycle management
-   Python application deployment with Gunicorn
-   Nginx reverse proxy configuration
-   Environment-based configuration and secret handling
-   Database connectivity and deployment troubleshooting
-   Service restart policies and post-reboot validation

## 9. Resume Description

**AWS Deployment -- AI-Based Automated Tumor Detection System**

Deployed an existing Flask-based AI application on AWS EC2 using Docker,
Gunicorn, and Nginx. Configured private Amazon RDS for MySQL
connectivity, S3 access through an EC2 IAM role, and Docker log
forwarding to CloudWatch. Implemented container restart behavior and
validated application recovery and browser accessibility after an EC2
reboot.

------------------------------------------------------------------------
