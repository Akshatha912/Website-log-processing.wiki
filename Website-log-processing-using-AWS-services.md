Steps:
![image](https://github.com/user-attachments/assets/30e17fba-2d5b-4191-8b28-68c44ff97696)

Step 1: Create S3 bucket 
        enable versioning
        create raw and processed folders:
![image](https://github.com/user-attachments/assets/1fc75014-a35a-4ca9-a6ad-68e79ec8d239)

Step 2: Create a Kinesis data stream with shard count 1:
![image](https://github.com/user-attachments/assets/1c210d7b-7cba-468f-bd85-8d1f334f9577)

Step 3: Create a Lambda Function - [Runtime: Python 3.12, IAM role: allow access to S3 and Kinesis]

A) Create an IAM Role for Lambda
Go to IAM > Roles > Create role
Trusted entity: Select Lambda
Permissions: Attach these policies:
AmazonS3FullAccess (for writing to S3 — use least privilege in real projects)
AmazonKinesisReadOnlyAccess
AWSLambdaBasicExecutionRole (for CloudWatch Logs)
Name the role: lambda-kinesis-s3-role

B) Create Lambda Function
Go to AWS Lambda > Create function
Choose Author from scratch
Name: ProcessKinesisLogs
Runtime: Python 3.12
Execution Role: Use existing role → select lambda-kinesis-s3-role

C) Add lambda code

D) Add Trigger from Kinesis Stream
Scroll to “Function overview”
Click “+ Add trigger”
Choose Kinesis
Stream: Select visitor-log-stream
Batch size: Keep default (100)
Starting position: LATEST
Click Add

Verification:  Go to your S3 bucket → processed/ folder → You should see .json files appearing with simulated log data.

![image](https://github.com/user-attachments/assets/821c8bb9-07a5-4fa6-8b1b-0bc3d7ee432d)

Step 4: Simulate Website Traffic with Python - create ec2 instance [only for simulating traffic]
A) Launch an EC2 Instance 
Go to EC2 > Launch Instance
Name: VisitorLogSimulator
Amazon Machine Image (AMI): Select Amazon Linux 2023 
Instance type: t2.micro 
Key pair: Create new key pair
Network settings: Allow SSH (port 22) from your IP
Click Launch

B) SSH into instance:
In command prompt: ssh -i your-key.pem ec2-user@<your-ec2-public-ip>

C) Install python and boto3
sudo yum install -y python3-pip
pip3 install boto3

D) Configure aws configure
aws configure
Enter access key and Secret access key and log into the ec2 instance

E) Upload the script on ec2 instance - code in new file
nano simulate_logs.py  #name of file

F) Run the script
python3 simulate_logs.py

![image](https://github.com/user-attachments/assets/65a8e35a-040e-4c91-a16b-2b32b4818718)

Step 5: Set Up Amazon Athena to Query Processed Logs in S3
A) Prepare the Athena Environment
Go to Amazon Athena
Set up the query result location:
Click on “Settings” (top-right gear icon)
Set query result location to:
s3://bucket name/athena-results/
Click Save

B) Create a Database in Athena
In the Athena query editor, run:
CREATE DATABASE visitor_logs_db;
Click "Run"

C) Create a Table for Processed Logs
CREATE EXTERNAL TABLE IF NOT EXISTS visitor_logs_db.logs (
  timestamp DOUBLE,
  user_id INT,
  action STRING,
  page STRING,
  device STRING
)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
WITH SERDEPROPERTIES (
  'serialization.format' = '1'
) 
LOCATION 's3://bucket_name/processed/'
TBLPROPERTIES ('has_encrypted_data'='false');
Click "Run"

D) Query the Logs Using SQL - verification to get number of actions per page

SELECT page, COUNT(*) AS page_views
FROM visitor_logs_db.logs
GROUP BY page
ORDER BY page_views DESC;

![image](https://github.com/user-attachments/assets/7a1c84a3-b006-418c-a1ed-199546b06846)



