<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-monitoring)

**Author:** Nii OB  
**Email:** niiobdavid@gmail.com

---

## VPC Monitoring with Flow Logs

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_3e1e79a1)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is a service that allows you to create a logically isolated virtual network within AWS, where you can launch and manage cloud resources in a secure and fully customizable networking environment.

It is useful because it gives you complete control over your network design, including IP address ranges, subnets, routing, and security settings, allowing you to build secure, scalable, and well-structured cloud architectures.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to troubleshoot VPC peering connection issues and learnt to monitor network traffic using VPC Flow logs.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was how detailed VPC Flow Logs are and how much information they provide about network traffic, such as source, destination, and traffic status.

### This project took me...

This project took me 20mins

---

## In the first part of my project...

### Step 1 - Set up VPCs

In this step, I will create two VPCs from scratch because it allows me to simulate separate network environments and generate traffic between them, which I can then monitor and analyze using VPC Flow Logs.

### Step 2 - Launch EC2 instances

In this step, I will launch an EC2 instance in each VPC, so I can use them to test the VPC peering connection later.

### Step 3 - Set up Logs

In this step, I will set up a way to track all inbound and outbound network traffic and set up a space that stores all of these records, because it allows me to monitor, analyze, and troubleshoot network activity, as well as improve security and visibility within my VPC.

### Step 4 - Set IAM permissions for Logs

In this step, I will give VPC Flow Logs the permission to write logs and send them to CloudWatch, then finish setting up the subnet's flow log because it ensures that network traffic data is successfully captured and stored, allowing me to monitor, analyze, and troubleshoot traffic patterns and security issues in AWS.

---

## Multi-VPC Architecture

I started my project by launching 2 VPCs, with 1 public subnet each and 0 private subnets each.

The CIDR blocks for VPCs 1 and 2 are 10.1.0.0/16 and 10.2.0.0/16. They have to be unique because overlapping IP address ranges would prevent proper routing between the VPCs, making communication impossible when using features like VPC peering.

### I also launched EC2 instances in each subnet

My EC2 instances' security groups allow All ICMP - IPv4 from  ALL IP addresses and all SSH traffic from all IP addresses. This is because I'll be doing a new ping test soon, and it's going to require the security group to allow in ICMP traffic from all IP addresses, not just from the other VPC.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_e7fa8775)

---

## Logs

Logs are records of events or activities that occur within a system, such as network traffic, user actions, or system operations, which help with monitoring and troubleshooting.

Log groups are collections of log streams that organize and store related logs together, making it easier to manage, search, and analyze log data efficiently.

### I also set up a flow log for VPC 1

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_e8398869)

---

## IAM Policy and Roles

I created an IAM policy so that I can define a rule that allows policy holders (eg. the VPC Flow Logs service) the ability to create log streams and upload them into Cloudwatch.

I also created an IAM role because I want to give VPC Flow Logs the permission to write and send logs to CloudWatch. We only want Flow Logs to have this access, not just any service.

A custom trust policy is a specific type of policy used to very narrowly define who can use a role.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_4334d777)

---

## In the second part of my project...

### Step 5 - Ping testing and troubleshooting

In this step, I will get Instance 1 to send test messages to Instance 2 because it allows me to generate network traffic that can be captured by VPC Flow Logs, helping me verify connectivity and analyze how traffic is recorded.

### Step 6 - Set up a peering connection

In this step, I will set up a peering connection link between my VPCs so VPC 1 and 2 can communicate directly with each other.

### Step 7 - Analyze flow logs

In this step, I will track the network data that has been collected on the VPCs and then analyse the data to extract insights.

---

## Connectivity troubleshooting

My first ping test between my EC2 instances had no replies, which means ICMP traffic could be blocked, by the security group or NACL, or traffic is being routed to the wrong path.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_99d4ba42)

I could receive ping replies if I ran the ping test using the other instance's public IP address, which means the second instance is actually allowing ICMP traffic.

---

## Connectivity troubleshooting

Looking at VPC 1's route table, I identified that the ping test with Instance 2's private address failed because I did not have a route in my VPC's route table that directs traffic from 1 VPC to the other.

### To solve this, I set up a peering connection between my VPCs

I also updated both VPCs' route tables so that traffic from 1 of the VPCs and heading to the other VPC's Private IPv4 address can get directed to go through the peering connection instead of the public internet.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_7316a13d)

---

## Connectivity troubleshooting

I received ping replies from Instance 2's private IP address! This means setting up the peering connection and the route table solved the connectivity error of the VPCs traffic not being able to navigate from one VPC to the other.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_4ec7821f)

---

## Analyzing flow logs

Flow logs tell us about the source and destination of the network traffic, the amount of data being transferred, and whether the traffic was accepted or rejected.

For example, the flow log I've captured tells us that traffic went from 13.246.221.109 to 10.1.10.13. We can also extract that the traffic was accepted by the security groups and network ACLs of my VPC.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_d116818e)

---

## Logs Insights

Logs Insights is a special tool withn Amazon CloudWatch that helps with analysing logs and creating visual charts and graphs using queries.

I ran the query "Return the top 10 byte transfers by source and destination IP addresses". This query analyzes the flow logs collected on EC2 Instance 1, and return the top 10 pairs of IP addresses based on the amount of data transferred between them.

![Image](http://learn.nextwork.org/genuine_navy_mysterious_monkey/uploads/aws-networks-monitoring_3e1e79a1)

---

---
