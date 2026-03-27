<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Three-Tier Web App

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-threetier)

**Author:** Shahid Sayed  
**Email:** shahidsayed399@gmail.com

---

## Build a Three-Tier Web App

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_2b3c4d5e)

---

## Introducing Today's Project!

In this project, I am setting up a three-tier architecture environment. I will first configure the presentation layer, then set up the application (logic) layer, and finally configure the database layer. After that, I will integrate all three layers to work together. I am doing this project to understand how real-world multi-tier applications are deployed and managed in cloud environments.

### Tools and concepts

Services I used include AWS Lambda, Amazon API Gateway, Amazon CloudFront, and Amazon S3.
Key concepts I learned include Lambda functions, API integration, CORS configuration, and building communication between the presentation tier and data tier.

### Project reflection

This project took me approximately 6 hours, including troubleshooting. The most challenging part was resolving the CORS configuration issues and establishing proper communication between Amazon CloudFront and Amazon API Gateway. It was most rewarding to successfully retrieve user data from the distributed site, confirming that requests from the presentation tier could communicate correctly with the backend services.

I chose to do this project today to gain more practical experience with integrating frontend and backend services in a serverless environment and to improve my understanding of CORS configuration and API communication.
Something that would make learning with NextWork even better is adding more guided debugging examples and architecture-level explanations for common issues.

---

## Presentation tier

For the presentation tier, I will set up the static files required to present the website over the internet to end users. These files will be stored in an Amazon S3 bucket, and I will use Amazon CloudFront for website distribution. I am using CloudFront because it improves performance by caching content at edge locations closer to users, reduces latency, and provides secure access to the S3 bucket.

I accessed my deployed website using the CloudFront distribution domain name. I also configured Origin Access Control (OAC) so that the S3 bucket allows access only through CloudFront and blocks direct public access, which improves the security of the website.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_3a4b5c6d)

---

## Logic tier

For the logic tier, I will set up an AWS Lambda function to process user requests and retrieve user data. I will use Amazon API Gateway to receive requests from the user and securely pass them to the Lambda function for processing.

The Lambda function retrieves user data from a DynamoDB table based on the user ID entered in the web application. The function uses the AWS SDK to connect to DynamoDB and query the table to fetch the required user information.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_6a7b8c9d)

---

## Data tier

For the data tier, I will set up an Amazon DynamoDB database to store user data. Currently, there is no data available to return to the web users. The application will start returning data once the database is created and populated with user records. The DynamoDB table will be connected with the AWS Lambda function, which will query the database and return the requested user information to the web application through API Gateway.

The partition key for my DynamoDB table is userId. This means the table looks up user data based on the userId entered by the user and returns all the values that belong to that specific userId.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_u1v2w3x4)

---

## Logic and Data tier

Once all three layers of my three-tier architecture are set up, the next step is to connect the presentation layer and the logic layer. This integration is required so that the API can receive and process the requests made by users through the distributed website.

To test my API, I visited the invoke URL of the production stage in API Gateway. This allowed me to verify whether the API was working correctly and able to retrieve user data. The result returned user data in JSON format, which confirmed the successful connection between the logic layer and the data tier.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_a112c3d5)

---

## Console Errors

The error in my distributed website occurred because there was an issue in the script.js file. The file I uploaded still contained the placeholder for the production-stage API URL instead of the actual API Gateway invoke URL.

To resolve the error, I updated the script.js file by replacing the placeholder text with the actual API Gateway production-stage invoke URL. I then reuploaded the file to the S3 bucket because the bucket was still storing the previous version of the file, which was causing the issue.

I encountered a second error after updating the script.js file. This error was related to a browser-side CORS issue because API Gateway, by default, allows access when the invoke URL is opened directly in the browser, but it blocks requests coming from the CloudFront-distributed website unless CORS is properly configured.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_a1b2c3d5)

---

## Resolving CORS Errors

To resolve the CORS error, I went to API Gateway and enabled CORS on the users resource. I made sure that the GET method was allowed and configured the CloudFront distribution domain as the allowed origin so that requests from the website could access the API successfully.

I updated the Lambda function to include CORS headers so that the browser can successfully access the API Gateway invoke URL and receive the response without restrictions. This involved modifying the function code to add the "Access-Control-Allow-Origin" header in the response.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_1qthryj2)

---

## Fixed Solution

We verified the successful connection between Amazon API Gateway and Amazon CloudFront by returning to the distributed site and retrieving user data again. In our final test, the user data was returned successfully, confirming that a request from the presentation tier can now retrieve data from the data tier.

![Image](http://learn.nextwork.org/exuberant_orange_gentle_water_snake/uploads/aws-compute-threetier_2b3c4d5e)

---

---
