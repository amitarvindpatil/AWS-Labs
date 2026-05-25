### S3- Labs Index

5. Lab:- Static Web Hosting
6. Lab: CORS - Cross Origin Resource Sharing
7. Lab: AWS S3 Event Notification
8. Lab: AWS s3 Encryption Options
9. Lab: AWS s3 Server access logs

#### Lab-5:- Static Web Hosting

    1. Create a bucket with projectName - "coffe-shop-sixcolor"
    2. Enable public block Access 
    3. Provide bucket policy as mention below
    4. upload objects/Static HTML files,logo,images,index.html and error.html
    5. Enable Static web hosting
    6. Optionally configure DNS CNAME to point to the Amazon URL. However your bucket-name must match the 
    custom domain name

#### Lab-6: CORS - Cross Origin Resource Sharing

    Lab:1 Deploy the static file hosting except the javascript files
    Lab2: Configure CORS
    1. Create bucket name: coffe-shop-sixcolor-script
    2. Enable public block access 
    3. upload countdown.js file
    4. add bucket policy similar as static web hosting
    5. Enable static web hosting
    6. goto coffe-shop-sixcolor bucket and replace index.html object with new index.html present in countdown.js folder
    7. goto coffe-shop-sixcolor-script goto static web hosting and copy url
    8. paste it into new index.html and upload it to coffe-shop-sixcolor bucket
    9. after the run the url on browser it's not showing countdown.js code because of CORS policy
    10. for enable CORS 
    11. goto coffe-shop-sixcolor-script permissions - CORS -EDIT
    CORS code: present in countdown.js bucket
    copy it and paste into CORS policy

#### Lab-7: AWS S3 Event Notification

    Create an SNS Topic
    1. goto SNS service - Topic
    2. Create Topic - 
    Standard Topic, Name:- S3EventAlerts - create 
    3. goto s3. Name:-S3EventsSixColor
    4. goto properties - Event Notification - Click on Event Create Notification
    5. Name:S3PutAlerts, select Event Types as per requirement, for now select
    AllObjectCreateEvents
    6. Destination - SNS Topic : S3EventAlerts - it shows error beacuse AccessPolicy Not configured
    7. goto SNS AccessPolicy - Edit 
    8. Copy SNS-Access-policy-example.json and paste it here replace placeholder
    9. Create Subsciber in SNS Topic
    10. protocol - Email Endpoint -email-id
    11. login to email-id and confirm the subscription
    12. Add the object into bucket and check the email

Lab-8: AWS s3 Encryption Options

    1. Create bucket with Enable Version
    2. goto properties - Defalt encryption 
    3. upload object into bucket - goto object specification
    4. check server side encryption applied to object
    5. edit and select SSE-KMS key - aws provided
    6. once you change the kms configuration the New Version Object consider as SSE-KMS key old one is allocated for default one
    7. check the version of object keys configuration

#### Lab-9: AWS s3 Server access logs

    1. create bucket sixcolor-access-logs
    2. bucket - sixcolor-source-code - properties - Edit server access logging Enable
    3. Destination - select bucket sixcolor-access-logs
    4. log-object-key-format = second option
    5. check the bucket policy of sixcolor-access-logs
    6. upload a file in sixcolor-source-code
    7. check sixcolor-access-logs the bucket log object is present
