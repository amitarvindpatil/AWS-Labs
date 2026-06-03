### S3- Labs Index

1. Lab: Bucket Creation and Bucket Policy Demo
2. Lab: Enable Bucket Version
3. Lab:-Configure Amazon S3 Replication
4. Lab: With S3 transfer Accerleration (Edge Locations)

#### Lab-1: Bucket Creation and Bucket Policy Demo

    1. goto s3 
    2. setup general configuration
    3. set bucket-name (unique)
    4. ACL-disable (configuration as per requirement)
    5. enable block public access : best practice
    6. Enable bucket version : best practice
    7. Configure Tags - best practice
    8. Configure Encryption - best practice
    9. Create Bucket

    Bucket policy demo
    1. goto permissions 
    2. edit bucket policy
    add below permissions

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "Statement1",
                "Effect": "Allow",
                "Principal": {
                    "AWS": "arn:aws:iam::<account-id>:role/role_name"
                },
                "Action": [
                    "s3:GetObject",
                    "s3:PutObject",
                    "s3:ListBucket"
                ],
                "Resource": [
                    "arn:aws:s3:::amit-test-230423/*",
                    "arn:aws:s3:::amit-test-230423"
                ]
            }
        ]
    }

    3. goto cross account CLI 
    4, create a file and try to upload it

    aws s3 cp local-file.txt s3://amit-test-230423/

#### Lab-2: Enable Bucket Version

    1. goto S3 bucket properties and Enable versioning
    2. also we can Suspend it from there
    3. Enable show version so we can check here version-ID

#### Lab-3:-Configure Amazon S3 Replication

    Step 1: Bucket creation
    1. Create Bucket in "code-for-s3-replication-source" in dev Account with enable versioning
    2. Create bucket in prod "code-for-s3-replication-destination" with enable versioning

    Step 2. Setup Replication
    1. goto dev accout bucket  code-for-s3-replication-source 
    2. Management section - replication Rule - Create
    3. Name: code-for-s3-replication-rpl-rule, Souce Bucket - Select apply to all objects in the bucket
    4. select Destination same or cross as per this senraio select specify bucket in another account
    5. pass the account-id and bucket-name code-for-s3-replication-destination
    6. select option change objects ownership to destination bucket ownership
    7. IAM Role :- Create a IAM Role
    8. Encryption and Change Storege class : as per requirement 
    9. Additional Replication Option: Enable RTC - Extra Charges (disable for the moment)
    10 after save, It allow to batch operation to choose existing data of bucket for replication 

    Step 3: setup a Permissions
    1. goto bucket code-for-s3-replication-destination - Permissions
    2. Copy the bucket policy - replace the placeholder of Account-ID (source) and IAM Role (source), bucket arn destination
    3. paste it into bucket policy

    {
    "Version":"2012-10-17",
    "Id":"",
    "Statement":[
       {
          "Sid":"Set-permissions-for-objects",
          "Effect":"Allow",
          "Principal":{
             "AWS":"arn:aws:iam::065025975285:role/service-role/s3crr_role_for_code-for-s3-replication-source-2027"
          },
          "Action":["s3:ReplicateObject", "s3:ReplicateDelete"],
          "Resource":"arn:aws:s3:::code-for-s3-replication-destination-2027/*"
       },
       {
          "Sid":"Set permissions on bucket",
          "Effect":"Allow",
          "Principal":{
             "AWS":"arn:aws:iam::065025975285:role/service-role/s3crr_role_for_code-for-s3-replication-source-2027"
          },
          "Action":["s3:GetBucketVersioning", "s3:PutBucketVersioning"],
          "Resource":"arn:aws:s3:::code-for-s3-replication-destination-2027"
       },
       {
        "Sid":"1",
        "Effect":"Allow",
        "Principal":{"AWS":"065025975285"},
        "Action":["s3:ObjectOwnerOverrideToBucketOwner"],
        "Resource":"arn:aws:s3:::code-for-s3-replication-destination-2027/*/*"
        }
        ]
     }

    
    Step 4: 
    1. Upload file in source bucket code-for-s3-replication-source

#### Lab-4: With S3 transfer Accerleration (Edge Locations)

    goto s3 bucket - properties - enable trasactional Transfer acceleration
    (region based feature) and chargable

    
