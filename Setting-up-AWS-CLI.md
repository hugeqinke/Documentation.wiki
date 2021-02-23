### Setting up AWS CLI ###

We'll use AWS CLI to connect with our projects.

1. Download AWS CLI from [here](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) for your respective operating system
2. To be able to connect to AWS, you'll need to set up your credentials.  First use the Access Key / Secret Key for the vtravel IAM role (not posted here)
3. Run `aws configure` to do quick configure.  We'll be using us-east-1 for our stuff
```console
$ aws configure
AWS Access Key ID [None]: [AWS access key e.g. AKIAIOSFODNN7EXAMPLE]
AWS Secret Access Key [None]: [Secret access key e.g. wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY]
Default region name [None]: us-east-1
Default output format [None]: json
```

4. You're all set


### Setting up SAM CLI ###

We'll use sam cli to do a one-click upload (or close to it) to our system.

1. For setup: [sam cli documentation](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)

2. For deploying your application: [sam cli hello world example](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started-hello-world.html)

### References ###
* https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-quickstart.html#cli-configure-quickstart-config
* https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started-hello-world.html

