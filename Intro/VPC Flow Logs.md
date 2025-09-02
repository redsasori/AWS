### VPC Flow logs are used to keep check of traffic, threshold and audit purposes.

**VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC**. Flow log data can be published to the following locations: Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose. The configured delivery path and permissions that enable network traffic logs to be sent to a destination like CloudWatch Logs or S3 are referred to as _subscriptions_. After you create a flow log, you can retrieve and view the flow log records in the log group, bucket, or delivery stream that you configured.

Flow logs can help you with a number of tasks, such as:

- **Diagnosing overly restrictive security group rules**
    
- **Monitoring the traffic that is reaching your instance**
    
- **Determining the direction of the traffic to and from the network interfaces**
    

Flow log data is collected outside of the path of your network traffic, and therefore does not affect network throughput or latency. You can create or delete flow logs without any risk of impact to network performance.

### Implementation

![[Pasted image 20250805122137.png]]

Steps to start monitoring VPC with the help of VPC flow logs:
1) Create a instance.
2) Connect to the instance and install Nginx
3) Check whether the nginx is running and is up.
4) Create a S3 bucket which will hold our log data.
5) Check the VPC ID on which our instance was created.
6) Go to the VPC and enable VPC Flow Logs 
7) In the storage options select S3 and then give the ARN of the S3 bucket.
8) Now the flow log is successfully configured.
9) To test it on nginx run a script which will curl from some website and grep random data. Keep it in a while loop so that we have some logs to read.
10) Go to the S3 bucket now it will have logs of the instance on which we performed the activity

Note: Make sure that on the Security Group(SG) which is used for instance it allows All Traffic, anywhere from IPV4.


![[Pasted image 20250805115949.png]]

![[Pasted image 20250805120724.png]]

