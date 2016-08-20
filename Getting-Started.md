
### 1. Setup a new express application

```
express myapp
npm i -S cloudhopper
```


### 2. Create an API Gateway

### 3. Create an empty Lambda function

### 4. Create a configuration json

Copy the following code in your `local.cloudhopper.json`

```
{
    lambda_function_name: "xxxxxx",
    apigateway_id: "xxxxx"
    "restApiId" : "<rest api>",
    "stageName": "<stage name>",
    "apiTitle": "<name of API, this will override API name>",
    "region": "<region>",
    "lambdaName": "<name of lambda function>",
    "tempFile": "<temp file which is in ignored list>",
    "lambdaArn": "<lambda_arn>",
    "stageVariables": {
        "development": { },
        "production": { }
    }
}
```

### 5. Deploy using cloudhopper

```
npm run cloudhopper -- setUpApi
npm run cloudhopper -- deploy
```


### External connections from Lambda

Lambda functions are run inside docker without any public DNS. This means you can not connect with external API. 
To configure this, we shall setup a NAT Routing.

1. Create new subnet for housing lambda. This is a private subnet since no IG is connected to it
2. Create another subnet and attach an Internet Gateway to it. We shall call this public subnet
3. Create a NAT Gateway on the public subnet.
4. Create a new route table with `0.0.0.0/0` to the NAT Gateway.
5. Configure your lambda function to reside in private subnet.

Note: You might like to create multiple subnets in different availability zones for more availability.