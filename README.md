# 100 Days of Clouds with KodeKloud - Days 21 - 30


Lets knock out the next 10 days. 


## Day 30: Enable Internet Access for Private EC2 using NAT Instance
## Day 29: Establishing Secure Communication Between Public and Private VPCs via VPC Peering
## Day 28: Creating a Private ECR Repository
## Day 27: Configuring a Public VPC with an EC2 Instance for Internet Access
## Day 26: Configuring an EC2 Instance as a Web Server with Nginx



## Day 25: Setting Up an EC2 Instance and CloudWatch Alarm

You know, setting up alarms always feels so weird. I feel like there needs to be a good way to test this stuff out because it's so much information. Anyway, the lab was straightforward. Just fill in the information. I need to up my monitoring game though. 

## Day 24: Setting Up an Application Load Balancer for an EC2 Instance

This was probably the second most involved lab we've done so far. We needed to create an Application Load Balancer (ALB) with the default EC2 instance as the computer in it's target group. I've only done this with Terraform so doing it in the console was different. If you navigate to EC2, you'll see the Load Balancing section at the bottom of the page. Click on that and press Create load balancer. This wizard will bring you through most of the things you'll need. You can create additional security groups (SGs) straight from this page and create target groups (TGs) as well. I needed to create these resources before I was able ot create the ALB. 

After the ALB was created, I wanted to verify my resource was working so AI suggested I just do a curl test to the ALB's DNS name. When I did that, I ran into a 503 error which AI told me I probably didn't point my TG to a specific target. I went back to my TG and realized I had to add my EC2 to the pool. Once I did that, I ran into a 504 issue which I googled. The AWS website said it's probably an network ACL blocking it which reminded me to check the SG attached to the EC2 instance. I noticed it had a weird inbound rule so I just made a new rule for HTTP(S). Once I did that, my curl test worked. 

I failed the lab the first time because I didn't put the correct name for my TG but once I corrected that, I passed the lab. 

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
