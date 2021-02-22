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

1. Run `docker images`.  Grab the image id for the one you want to upload to ecr.

2. Check [the ecr repository](https://us-east-1.console.aws.amazon.com/ecr/repositories?region=us-east-1) to see if there's already an image uploaded for this project.  If not




