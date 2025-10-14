<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-monitoring)

**Author:** PATRICK ADDAI  
**Email:** patrickaddai1689@gmail.com

---

## VPC Monitoring with Flow Logs

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_3e1e79a1)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is the fundational AWS service that let us control the underlying network for our resources, so that we can control traffic flow, monitor for security, organise our resources.

### How I used Amazon VPC in this project

In todays project, I achieved two big milestones! First, I learnt to troubleshoot VPC peering connectivity issues. Secondly, I learnt how to monitor network traffic using VPC Flow Logs.

### One thing I didn't expect in this project was...

Log insights has lots of built in quieries that give us many many option on how to analyse network traffic

### This project took me...

This project took me 2 and half hours. Including practice time

---

## In the first part of my project...

### Step 1 - Set up VPCs

In this step, I will set up two vpc from scratch in minutes. Networking monitoring can still be done with just a single VPC, but it's great to have the extra challenge and tackle VPC peering in this project too!

### Step 2 - Launch EC2 instances

In this step, I launch two EC2 instances - one in each VPC. Doing this  is important to set up the reminder of my project - my EC2 instances will generate traffic that VPC Flow Logs will monitor. 

### Step 3 - Set up Logs

In this step, I am Setting VPC Flow Log to track all inbound and outbound network traffic and also set up a space that stores all of these records.

### Step 4 - Set IAM permissions for Logs

In this step, I provide VPC Flow Logs with the permission to create Logs and upload them into my log group in CloudWatch.

---

## Multi-VPC Architecture

I started my project by launching a two VPCs. I created two public subnets i.e. one public subnet in each VPC) with no private subnets.

The CIDR blocks for VPCs 1 and 2 are 10.1.0.0/16 and 10.2.0.0/16. They have to be unique so that the IP addresses of their resources don't overlap. Having overlapping IP addresses could cause routing conflicts and connectivity issues!

### I also launched EC2 instances in each subnet

My EC2 instances' security groups allow SSH traffice and ICMP type traffic. This is because EC2 instance Connect will need to access our EC2 instance using SSH-type traffic, and because we need to allow ICMP type traffic for connectivity text later.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_e7fa8775)

---

## Logs

Logs are like a diary for your computer systems. They record everything that happens, from users logging in to errors popping up.

A log group is a group of log streams that share the same retention, monitoring, and access control settings. Logs from the same source or application will go into the same log group, BUT logs are also region-specific. This means log data gets created and saved in the region it was created, although you can use CloudWatch dashboards to bring together logs from different regions.

### I also set up a flow log for VPC 1

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_e8398869)

---

## IAM Policy and Roles

I created the IAM policy so that I can define a rule that allows policy holders e.g. our VPC Flow Logs service, the ability to create log streams and upload them into CloudWatch.

I also created an IAM role because service like VPC Flow Log have to be associated with a role instead of JSON! Creating an IAM role will be necessary to give my VPC Flow Logs the access needs to record and upload logs.

A custom trust policy is specific type of policy! They're different from IAM policies. While IAM policies help you define the actions a user/service can or cannot do, custom trust policies are used to very narrowly define who can use a role.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_4334d777)

---

## In the second part of my project...

### Step 5 - Ping testing and troubleshooting

In this step , we are generating network traffic! This becomes important when we are communicating about cloudworks/cloud networking/or cloud engineering.

### Step 6 - Set up a peering connection

In this step I am Setting up a connection link between VPCs so that they can talk to each other.

### Step 7 - Analyze flow logs

In  this step I am tracking the network data that's been collected on our VPCs and then analyse that data to extract insights.

---

## Connectivity troubleshooting

My first ping test between my EC2 instances had no replies, which means ICMP traffic could be blocked by the security group/network ACLs; or maybe my traffic is being routed to a wrong path.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_99d4ba42)

I could receive ping replies if I ran the ping test using the other instance's public IP address, which means Instance 2 is correctly configured to respond to ping requests, and Instance 1 can actually communicate with Instance 2 if it traffic goes across the public internet.

---

## Connectivity troubleshooting

Looking at VPC 1's route table, I identified that the ping test with Instance 2's private address failed because I do not have a route in my VPC route table that directs traffic from one VPC to another.

### To solve this, I set up a peering connection between my VPCs

I also updated both VPCs' route tables so that trafiic traffic from oneof the VPCs and heading to the other VPC private IPv4 address can get directed to go through the peering connection instead of the public internet.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_7316a13d)

---

## Connectivity troubleshooting

I received ping replies from Instance 2's private IP address! This means setting up a peering connection and the route table solved the connectivity error of our VPCs' traffic not being able to navigate from one VPC to another.

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_4ec7821f)

---

## Analyzing flow logs

Flow logs tell us about the source and destination of the network traffic, the amount of data being traffered, whether the traffic was accepted or rejected.

For example, the flow log I've captured tells us that traffic went from 10.1.10.86 to 54.210.225.137

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_d116818e)

---

## Logs Insights

Logs Insights is a CloudWatch feature that analyzes your logs. In Log Insights, you use queries to filter, process and combine data to help you troubleshoot problems or better understand your network traffic!

I ran the query 'Return the top 10 byte transfers by source and destination IP addresses'. This query analyzes the flow logs collected on EC2 instance 1, and return the top 10 pairs of IP addresses based of data transferred between them!

![Image](http://learn.nextwork.org/refreshed_amber_shy_cantaloupe/uploads/aws-networks-monitoring_3e1e79a1)

---

---
