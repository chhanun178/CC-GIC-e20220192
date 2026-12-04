# Midterm Practical Exam — Variant 7 (Golden AMI Web Fleet with Target-Tracking Scaling)

- **Student name:** NOY CHHANUN
- **Student ID:** e20220192
- **Learner Lab user name:** voclabs/user5623088=NOY_CHHANUN
- **Date completed:** December 4, 2026

## 1. Custom VPC & Routing
![scale-vpc subnets and public route table](images/01-scale-vpc-routing.png)

## 2. Golden AMI
![golden-web-v1 available, builder terminated](images/02-golden-ami-available.png)

## 3. Launch Template
![golden-lt details](images/03-golden-lt-details.png)

## 4. Security Group Chaining
![app-sg allows HTTP from lb-sg only](images/04-app-sg-chained.png)

## 5. Target-Tracking Policy
![cpu50-policy on golden-asg](images/05-cpu50-policy.png)

## 6. Load Test & Scale-Out
![CPU load and AlarmHigh in alarm](images/06-load-alarm-firing.png)
![Scale-out activity and two healthy targets](images/07-scale-out-healthy.png)

## 7. Page Through the Load Balancer
![Golden AMI page through golden-alb](images/08-alb-golden-page.png)

## 8. README Question
**Started but not enabled — what happens at scale-out, and why (1–3 sentences):**

When `golden-asg` scales out, every newly launched instance would boot without `httpd` running, causing it to fail the `golden-tg` HTTP health checks on port 80, be marked `Unhealthy`, and enter a replacement loop instead of serving traffic. This happens because `systemctl start` only runs Apache in the current session of `ami-builder`, whereas `systemctl enable` is required to configure systemd to start `httpd` automatically at boot on new instances launched from `golden-web-v1` (since the Launch Template User Data does not start the service).

## Clean-Up Confirmation
- [x] `golden-asg`, `golden-lt`, `golden-alb`, `golden-tg`, AMI `golden-web-v1` (deregistered) and its snapshot, `app-sg`, `lb-sg`, `scale-igw`, and `scale-vpc` deleted.
