# 100 Days of Clouds with KodeKloud - Days 21 - 30


Lets knock out the next 10 days. 


## Day 30: Enable Internet Access for Private EC2 using NAT Instance
## Day 29: Establishing Secure Communication Between Public and Private VPCs via VPC Peering
## Day 28: Creating a Private ECR Repository
## Day 27: Configuring a Public VPC with an EC2 Instance for Internet Access
## Day 26: Configuring an EC2 Instance as a Web Server with Nginx
## Day 25: Setting Up an EC2 Instance and CloudWatch Alarm
## Day 24: Setting Up an Application Load Balancer for an EC2 Instance



## Day 23: Data Migration Between S3 Buckets Using AWS CLI

```
aws s3api create-bucket --bucket devops-sync-69723865 --region us-east-1
aws s3 ls      # Confirms your new bucket was created

aws s3 cp s3://devops-s3-69723865/ \
    s3://devops-sync-69723865/ \
    --recursive --source-region us-east-1 --region us-east-1

aws s3 ls s3://your-bucket-name      # Shows the content of the specified bucket
```

So I got all of these commands from the AWS website. I just had to piece it together but I avoided using AI for this lab. Good AWS reinforcer. 

## Day 22: Configuring Secure SSH Access to an EC2 Instance

Okay this was a process lol. I need to go back over this because I don't remember it from the RHCSA but it was good practice. 



## Day 21: Setting Up an EC2 Instance with an Elastic IP for Application Hosting

My first thought it to create the Elastic IP first and then creat the EC2 instance and attach the IP to the instance. I think I can just create the Elastic IP during the EC2 instance wizard so I"ll take that approach.

UPDATE: It was the former approach. I had to create the instance first and then the IP. Then I had to attach it.
