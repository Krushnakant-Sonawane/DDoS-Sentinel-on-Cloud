## DDoS Sentinel on Cloud – AI-Based DDoS Detection & Mitigation System

### Project Overview

DDoS Sentinel on Cloud is an intelligent cloud-native cybersecurity solution developed to detect, monitor, and mitigate Distributed Denial-of-Service (DDoS) attacks in real time.

The system leverages Artificial Intelligence and AWS Cloud Services to analyze incoming traffic, identify malicious patterns, automatically block suspicious IP addresses, and generate instant alerts before application availability is impacted.

This project was developed as a Final Year B.Tech Project in Computer Science & Engineering at D Y Patil International University, Pune.

---

## Problem Statement

Distributed Denial-of-Service (DDoS) attacks continue to be one of the most common threats to cloud-hosted applications.

Traditional security solutions often require manual intervention and may fail to respond quickly to rapidly evolving attack patterns.

The objective of this project is to provide an automated, scalable, and intelligent cloud security solution capable of:

* Detecting malicious traffic patterns
* Identifying attack sources
* Automatically mitigating threats
* Monitoring traffic in real time
* Alerting administrators instantly

---

## Key Features

### AI-Based Attack Detection

Machine Learning-based classification of incoming traffic patterns.

### Real-Time Traffic Monitoring

Continuous monitoring and logging of application traffic.

### Automated Threat Mitigation

Automatic blocking of malicious IP addresses using AWS WAF.

### Serverless Processing

AWS Lambda functions process traffic logs without managing servers.

### CloudWatch Monitoring

Real-time monitoring and logging of security events.

### Instant SNS Notifications

Email alerts are generated whenever an attack is detected.

### Dynamic Dashboard

Interactive dashboard displaying:

* Traffic statistics
* Attack logs
* Blocked IPs
* Security metrics

---

## AWS Services Used

| Service                   | Purpose                 |
| ------------------------- | ----------------------- |
| Amazon EC2                | Web Application Hosting |
| Application Load Balancer | Traffic Distribution    |
| Amazon S3                 | ALB Log Storage         |
| AWS Lambda                | Automated Processing    |
| AWS WAF                   | Dynamic IP Blocking     |
| Amazon SNS                | Security Alerts         |
| Amazon CloudWatch         | Monitoring & Logs       |
| Amazon DynamoDB           | Dashboard Data Storage  |

---

## System Architecture

```text
Internet Users
      │
      ▼
Application Load Balancer (ALB)
      │
      ▼
EC2 Hosted Web Application
      │
      ▼
ALB Access Logs
      │
      ▼
Amazon S3
      │
      ▼
Log Processor Lambda
      │
      ▼
AI Detection Lambda
      │
      ▼
AWS WAF IP Set
      │
      ▼
Block Malicious Traffic
      │
      ├────────► Amazon SNS Alerts
      │
      ├────────► CloudWatch Monitoring
      │
      └────────► DynamoDB Dashboard
```

---

## Project Workflow

### Step 1

Traffic reaches the Application Load Balancer.

### Step 2

ALB logs are stored automatically in Amazon S3.

### Step 3

S3 triggers the Log Processor Lambda.

### Step 4

Traffic features are extracted and sent to the AI Detection Lambda.

### Step 5

The Machine Learning model predicts whether traffic is normal or malicious.

### Step 6

Detected attacker IP addresses are automatically added to AWS WAF.

### Step 7

AWS WAF blocks future requests from malicious sources.

### Step 8

CloudWatch logs events and SNS sends email alerts.

### Step 9

Dashboard displays attack statistics and blocked IP information.

---

## Dashboard Features

* Real-Time Monitoring
* Attack Traffic Statistics
* Blocked IP Tracking
* Security Metrics Visualization
* CloudWatch Integration
* Auto Refresh Dashboard

---

## Results

The implemented solution successfully:

* Detected simulated DDoS attack traffic
* Automatically blocked malicious IP addresses
* Generated real-time security alerts
* Logged events in CloudWatch
* Stored attack information in DynamoDB
* Displayed security metrics through a monitoring dashboard

---

## Technologies Used

```text
Python
AWS Cloud Services
Machine Learning
Cloud Computing
Cybersecurity
DevOps
Linux
Serverless Computing
```

---

## Team Members

### Krushnakant Sonawane

Project Developer

### Harshada Jagtap

Project Developer

---

## Project Mentor

### Prof. Monika Kapgate

Project Guide & Mentor

---

## Special Acknowledgement

### Prof. Swapnil Wagmare

For valuable support, guidance and motivation throughout the project development lifecycle.

---

## Future Enhancements

* Advanced AI Models
* Multi-Layer Threat Detection
* Real-Time Analytics Engine
* Global Threat Intelligence Integration
* Automated Incident Response Workflows

---

## Institution

D Y Patil International University (DYPIU), Pune

Bachelor of Technology (B.Tech)
Computer Science & Engineering

Academic Year: 2025–2026

---

## License

This project is developed for academic and educational purposes.
This README will look like a serious cloud security project and is strong for DevOps, Cloud, AWS, and Cybersecurity roles. 🚀
