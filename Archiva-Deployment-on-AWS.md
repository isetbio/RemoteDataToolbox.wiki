We have an Archiva server running on Amazon Web Services.  We intend to use this with the Remote Data Toolbox and isetbio.

Here are some notes about the deployment and how it works.  I (benjamin.heasly@gmail.com) hope this will be useful for:
 * isetbio team members who want to know what's up
 * isetbio admins who might need to work on the server
 * anyone who wants to set up an Archiva server to work with Remote Data Toolbox, or any other reason!

# The Server
Visit the server with your browser: http://52.32.77.154.  As a guest, you can browse any of the repositories.  If you have an admin account, you can do more.

# Amazon Web Services
The server is running on [AWS](https://aws.amazon.com/).  We chose AWS because we are already using AWS for other work at the [Brainard Lab](https://color.psych.upenn.edu/), and we already had the account set up.  Please contact Ben (benjamin.heasly@gmail.com) or David (brainard@psych.upenn.edu) if you are a team member who needs credentials to access the account.

[Google Cloud Computing](https://cloud.google.com/) would have been a good alternative to AWS, which we happened not to pursue.

# Docker
We are Deploying Archiva via Docker.  Here is the [Dockerfile on GitHub](https://github.com/benjamin-heasly/archiva-docker).

Here is the [DockerHub project](https://hub.docker.com/r/ninjaben/archiva-docker/), which automatically builds Docker images based on the GitHub repository and makes them available to the public.

Our Dockerfile configures Docker to separate the Archiva binaries from the project-specific config and data.  This makes it possible to mount in a volume of project-specific config and data at container launch time.  This should make the deployment easier to maintain, back up, and [scale horizontally](http://stackoverflow.com/questions/5401992/what-does-scale-horizontally-and-scale-vertically-mean), if we need to do these things.

# Elastic Container Service
Since we are using a Docker container, we can deploy the server via Amazon's [Elastic Container Service](http://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_GetStarted.html).

This lets us declare our configuration in files: the Docker file which defines our Archiva Docker image, and some JSON (see below) which tells Amazon how to launch a running instance.

Declaring our configuration in files is nice.  It helps us avoid writing and remembering to update home brewed documentation of the form "Click this, then you should see this, then type this..."

# Elastic Block Storage
We set up our Archiva Docker image to separate the Archiva binaries from our project-specific configuration and data.  We put this configuration and Data on an [EBS](https://aws.amazon.com/ebs/) volume.  This is a volume that lives on Amazon, which is separate from any specific running container.

To make backups of our server, we can take snapshots of our EBS volume.  Amazon stores these backups on [S3](https://aws.amazon.com/s3/).

We can use these snapshots when we spin up new Archiva instances.  We just have to attach the volume to the container at launch time.  See JSON below for some details.  There are several cases when we may want to do this:
 * routine maintenance
 * if we want to scale out the service to make it more available
 * if we want to replicate the data across [Availability Regions](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html).

# Elastic Compute Cloud Launch Configuration and Auto Scaling Group

# Elastic IP and DNS / Route53

# Regions and Availability

# Appendix: ECS task definition JSON
For reference, here is the JSON which tells AWS how to launch our Docker container.

Key parts:
 * `portMappings` tells AWS to make the server available to the public at the default HTTP port `80`.
 * `volumes` and `mountPoints` make our EBS volume available inside the running Docker container.

The rest is more or less default.

```
{
  "requiresAttributes": [],
  "taskDefinitionArn": "arn:aws:ecs:us-west-2:547825153113:task-definition/brainard-archiva:1",
  "status": "ACTIVE",
  "revision": 1,
  "containerDefinitions": [
    {
      "volumesFrom": [],
      "memory": 6000,
      "extraHosts": null,
      "dnsServers": null,
      "disableNetworking": null,
      "dnsSearchDomains": null,
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ],
      "hostname": null,
      "essential": true,
      "entryPoint": null,
      "mountPoints": [
        {
          "containerPath": "/var/archiva",
          "sourceVolume": "brainard-archiva",
          "readOnly": null
        }
      ],
      "name": "brainard-archiva",
      "ulimits": null,
      "dockerSecurityOptions": null,
      "environment": [],
      "links": null,
      "workingDirectory": null,
      "readonlyRootFilesystem": null,
      "image": "ninjaben/archiva-docker",
      "command": null,
      "user": null,
      "dockerLabels": null,
      "logConfiguration": null,
      "cpu": 0,
      "privileged": null
    }
  ],
  "volumes": [
    {
      "host": {
        "sourcePath": "/var/archiva"
      },
      "name": "brainard-archiva"
    }
  ],
  "family": "brainard-archiva"
}
```