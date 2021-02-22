This document will take you through the process of creating a new project, creating docker images for it, and deploying/running the image on ECS.

### Part 1: Create a docker image
1. Create a new project
`mkdir yelp_fetcher`

2. Add the components into the project.  See this [repo](https://github.com/hugeqinke/yelp_fetcher) for the final directory structure
```
mkdir src
touch requirements.txt
touch Dockerfile

cd src
touch yelp_fetcher.py

```

3. After you add your code, it's time to dockerize the project.  Create the docker image in the project's root directory
```
docker build -t yelp_fetcher .
```

4. Check to see if the image was created.  For this example, the image name should be 'yelp_fetcher'. 
```
docker images
```

### Part 2: Deploying to ECR

ECS can retrieve images from both ECR and dockerhub.  For this example, we'll be using ECR to keep everything within AWS for now.  The AWS documentation has some pretty good [documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) on setting all this up already, but here's how it would look with the yelp_fetcher project with pictures.


1. Run `docker images`.  Grab the image id for the one you want to upload to ecr.  Our image has the image id b4b92c84645f
<p align="center">
    <img src="https://github.com/hugeqinke/Documentation/blob/main/dockerupload.png" width="50%" height="50%" align="center">  
</p>

2. Check [the ecr repository](https://us-east-1.console.aws.amazon.com/ecr/repositories) to see if there's already an image uploaded for this project.  If not, follow these steps to [create a new repository](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-create.html).

<p align="center">
  <img src="https://github.com/hugeqinke/Documentation/blob/main/createrepo.png" width="50%" height="50%">
</p>

<p align="center">
  <img src="https://github.com/hugeqinke/Documentation/blob/main/create.png" width="50%" height="50%">
</p>

3. Prepare the upload.  Follow these instructions to get the [aws account id](https://docs.aws.amazon.com/IAM/latest/UserGuide/console_account-alias.html#FindingYourAWSId).  Just run `aws sts get-caller-identity` or find the id under the user in IAM. 
```
docker tag b4b92c84645f [aws_account_id].dkr.ecr.region.amazonaws.com/yelp_fetcher
```

4. Docker needs the AWS creds to be able to upload to ECR.  Run this command to login:
```alias awsdocker="docker login -u AWS -p $(aws ecr get-login-password --region us-east-1) [aws_account_id].dkr.ecr.us-east-1.amazonaws.com"```

5. (optional) To make this less of a headache, create an alias for the login process.

6. Upload the image to ECR.  
```docker push aws_account_id.dkr.ecr.region.amazonaws.com/yelp_fetcher```

6. We're now ready to create a cluster and run our ECS task. 

### Part 3: Create the cluster ###
1. View [existing clusters](https://console.aws.amazon.com/ecs/home?region=us-east-1#/clusters).  Should these not suffice, feel free to create new clusters.  To bet started, click on **Create Cluster**

2. Select ***Networking Only***.  This operation will create a container that runs on AWS Fargate, which allocates and charges for resources on-demand.

<p align="center">
  <img src="https://github.com/hugeqinke/Documentation/blob/main/clulster.png" width="50%" height="50%">
</p>

3. Give your cluster a name.  Make sure to check **Create VPC** and use the default values.  When you're all set, hit ***Create***. 
<p align="center">
  <img src="https://github.com/hugeqinke/Documentation/blob/main/configurecluster.png" width="50%" height="50%">
</p>

### Part 4: Creating and Running Tasks ###
1. Head over to [task definitions](https://console.aws.amazon.com/ecs/home?region=us-east-1#/taskDefinitions).  For a new task, click on **Create a new Task Definition**.  Otherwise, select a task and click **Create a new revision**.

2. Choose **Fargate** for the task type.  My wallet will thank you

3. Provide a **Task Definition Name**, select _ecsTaskExecutionRole_ for **Task Role** and **Task execution role**.  

4. Keep the task size inputs as low as possible.  Set **Task Memory** to 0.5GB and **Task CPU (vCPU)** to 0.25 vCPU wherever possible to minimize cost. Most of the batch job's we'll be running for now shouldn't need too much resources, but some tasks might need more in the future.

5. Add the container.  For memory, make sure to provision a soft/hard limit less than what you selected for **Task Memory**
<p align="center">
  <img src="https://github.com/hugeqinke/Documentation/blob/main/Container.png" width="50%" height="50%">
</p>

6. If application requires them, add any additional args or environment parameters under **Environment**.  For example, this will run the python task with command line args equivalent to `python yelp_fetcher.py --country japan --region tokyo`
<p align="center">
  <img src=":https//github.com/hugeqinke/Documentation/blob/main/EnvironmentVariables.png" width="50%" height="50%">
</p>




7. The final settings should look similar to below.  You're now ready to run the container!
<p align="center">
  <img src="https://github.com/hugeqinke/Documentation/blob/main/Task.png" width="50%" height="50%">
</p>

### Part 5: Running the container ###
1. On the [task definitions](https://console.aws.amazon.com/ecs/home?region=us-east-1#/taskDefinitions) page, select the task you want to run.  Under **Actions** choose run task.

2. Key parameters to select: 

* __Fargate__ for **Launchtype** 
* The cluster vpc  (10.0.0.0/16) for **Cluster VPC**
* Any value from the dropdown for **Subnet**

3. Click on **Run task** to run the task.  You can now monitor the execution progress of the task on the dashboard.



### Resources ###
https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html
https://docs.aws.amazon.com/AmazonECS/latest/userguide/fargate-getting-started.html
https://lobster1234.github.io/2017/12/03/run-tasks-with-aws-fargate-and-lambda/
