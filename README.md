# ☁️ AWS CloudWatch CPU Monitoring & SNS Email Alerting

A hands-on AWS lab demonstrating how to monitor an Amazon EC2 instance with **Amazon CloudWatch** and send automated email notifications through **Amazon SNS** when CPU utilization reaches a defined threshold.

## 📌 Project Overview

In this lab, an Amazon EC2 instance was launched and configured for monitoring. A CloudWatch alarm was created for the instance's `CPUUtilization` metric. Amazon SNS was connected to the alarm so that an email notification could be sent when the alarm entered the **In alarm** state.

## 🎯 Objectives

- Launch and verify an Amazon EC2 instance.
- Create an Amazon SNS Standard topic.
- Subscribe an email endpoint and confirm the subscription.
- Select the EC2 `CPUUtilization` metric in CloudWatch.
- Configure a threshold-based CloudWatch alarm.
- Connect the alarm to SNS for email notifications.
- Generate CPU load and verify the alert workflow.

## 🧰 AWS Services & Tools

| Service / Tool | Purpose |
|---|---|
| Amazon EC2 | Hosts the Linux virtual machine being monitored |
| Amazon CloudWatch | Collects CPU metrics and evaluates the alarm condition |
| Amazon SNS | Delivers alarm notifications by email |
| Amazon Linux 2023 | Operating system used on the EC2 instance |
| `stress-ng` | Generates CPU load for alarm testing |

## ⚙️ Lab Configuration

| Setting | Value |
|---|---|
| EC2 instance name | `CloudWatch-Lab-Server` |
| Instance type | `t3.micro` |
| Operating system | Amazon Linux 2023 |
| AWS Region | `us-east-1` (US East – N. Virginia) |
| SNS topic | `CloudWatch-CPU-Alerts` |
| CloudWatch alarm | `High-CPU-Alarm-Lab` |
| Metric | `CPUUtilization` |
| Statistic | Average |
| Period | 1 minute |
| Threshold type | Static |
| Alarm condition | Greater than or equal to 70% |
| Notification action | SNS email notification when **In alarm** |

## 🛠️ Implementation Steps

### 1. Launch the EC2 instance

Created an EC2 instance named `CloudWatch-Lab-Server` using Amazon Linux 2023 and the `t3.micro` instance type. After launch, the instance was verified in the EC2 console and its status checks passed.

![EC2 instance configuration](images/01-ec2-instance-configuration.webp)

![EC2 instance running](images/02-ec2-instance-running.webp)

### 2. Create an SNS topic

Created an SNS topic named `CloudWatch-CPU-Alerts` with the **Standard** topic type. This topic is used as the destination for CloudWatch alarm notifications.

![SNS topic creation](images/03-sns-topic-creation.webp)

![SNS topic created](images/04-sns-topic-created.webp)

### 3. Subscribe and confirm an email endpoint

Added an email subscription to the SNS topic. Opened the AWS subscription confirmation email and confirmed the subscription. The SNS console then showed the subscription status as **Confirmed**.

![SNS email confirmation request](images/05-sns-email-confirmation-request.webp)

![SNS subscription confirmation page](images/06-sns-subscription-confirmed.webp)

![SNS confirmed subscription details](images/07-sns-confirmed-subscription-details.webp)

### 4. Select the EC2 CPU metric

In Amazon CloudWatch, selected the `CPUUtilization` metric for the `CloudWatch-Lab-Server` EC2 instance.

![CloudWatch CPU metric selection](images/08-cloudwatch-cpu-metric-selection.webp)

### 5. Configure the CloudWatch alarm

Configured a static alarm condition using:
- Metric: `CPUUtilization`
- Statistic: `Average`
- Period: `1 minute`
- Threshold: greater than or equal to `70%`

Named the alarm `High-CPU-Alarm-Lab`.

![CloudWatch alarm metric conditions](images/09-cloudwatch-alarm-metric-conditions.webp)

![CloudWatch alarm details](images/11-cloudwatch-alarm-details.webp)

### 6. Configure the SNS notification action

Set the alarm state trigger to **In alarm** and selected the existing SNS topic `CloudWatch-CPU-Alerts`. The confirmed email subscription is the notification endpoint for this topic.

![CloudWatch SNS notification action](images/10-cloudwatch-sns-notification-action.webp)

### 7. Generate CPU load and test the notification

Connected to the EC2 instance and used the following commands to install `stress-ng`, inspect CPU usage, and generate CPU load for testing:

```bash
sudo dnf install -y stress-ng
top
stress-ng --cpu $(nproc) --timeout 180s &
top
```

The CPU load was generated for 180 seconds. The lab notification test was reported as successful when the High CPU Alarm email was received. The screenshots supplied for this README document the EC2, SNS subscription, metric selection, and alarm configuration stages; they do not include a screenshot of the alarm entering **In alarm** or the resulting alarm email.

## 📚 Key Learnings

- How to launch and verify an EC2 instance.
- How to create an SNS topic and confirm an email subscription.
- How to locate EC2 metrics in CloudWatch.
- How to configure a threshold-based CloudWatch alarm.
- How to connect CloudWatch alarms to SNS notifications.
- How CPU load testing can be used to validate a monitoring and alerting workflow.

## 🔐 Security & Cleanup

- Do not leave SSH access open to `0.0.0.0/0` after testing. Restrict the inbound SSH rule to **My IP** or remove it when remote access is no longer required.
- Terminate the EC2 instance after completing the lab.
- Delete the CloudWatch alarm and SNS topic if they are no longer needed.
- Check the AWS console after cleanup to ensure that no lab resources remain running.

## ✅ Conclusion

This hands-on exercise demonstrated an end-to-end AWS monitoring and notification workflow. CloudWatch monitors EC2 CPU utilization, evaluates the configured threshold, and uses SNS to deliver email notifications when the alarm condition is met.

---

**Technologies:** AWS EC2 · Amazon CloudWatch · Amazon SNS · Amazon Linux 2023 · stress-ng
