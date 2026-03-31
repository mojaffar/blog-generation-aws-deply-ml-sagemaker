This repo has two project.
. Blog generation by using AWS

1. Need to create S3 bucker where we will generate blog in txt format
2. Need to create Lambda funciton 
3. Need to create API gateway for the stage dev(if required we can create for ther others like produ, test, UAT)
4. Once we post our request then using end point API gate way will trigger lanbda and lambda calling llm to generate and store blog in s3 bucket.


. Deploy model using sagemaker
1. We have to create domain and using domain we can open sagemake studio where we can create project and that project can have multiple feature for the work around.
2. We have to create notebook instance and in that we can write code for training and deploying model.
3. Once we train the model then we can deploy the model and using endpoint we can do
inference and get the result.

For more details, please visit 
https://github.com/aristsakpinis93/generative-ai-immersion-day/tree/main