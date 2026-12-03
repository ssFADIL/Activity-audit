# EXPERIMENT 5 - AUDITING CLOUD ACTIVITY USING AWS CLOUDTRAIL

NAME: SYED FADIL S

REG. NO: 212225040454

# OBJECTIVE
To audit and monitor cloud activity in AWS using AWS CloudTrail by viewing and analyzing recorded AWS events and identifying important audit information such as user identity, event name, event time, AWS service, region, and operation status.

# REQUIREMENTS
AWS Account
Web Browser
Internet Connection
Amazon S3 Access
AWS CloudTrail
# PART A - ACCESS AWS CLOUDTRAIL
# Step 1: Login to AWS
Open the AWS Management Console.

Sign in using your AWS account.

In the AWS search bar, type CloudTrail.

Select AWS CloudTrail.

<img width="1261" height="560" alt="Screenshot 2026-12-03 141522" src="https://github.com/user-attachments/assets/b404b191-dee5-45b7-b319-076c1e4c3d94" />

# Step 2: Open Event History
In the CloudTrail navigation menu, select Event history.
CloudTrail displays recent AWS activity.
Review the available events.
The Event History page displays information such as:

Event time
Username
Event name
Event source
Resource type
Resource name

<img width="1248" height="537" alt="Screenshot 2026-12-03 141533" src="https://github.com/user-attachments/assets/e380b037-1f15-4d8d-8998-841f1254a0d8" />


# PART B - ANALYZE A CLOUDTRAIL EVENT
Step 3: Select an Event
From the Event History list, an S3-related event was selected.

The event selected was:

CreateBucket

The event details were opened and analyzed.

<img width="705" height="293" alt="image" src="https://github.com/user-attachments/assets/dd7fdb18-890d-4a0e-97de-47f8c9ed6c49" />

# Step 4: Analyze the CreateBucket Event
The CreateBucket event indicates that an Amazon S3 bucket creation operation occurred.

<img width="521" height="411" alt="image" src="https://github.com/user-attachments/assets/3d3697f2-34b1-4277-9d8e-cccd8a1f0347" />

# Meaning of Important Fields


<img width="712" height="485" alt="image" src="https://github.com/user-attachments/assets/56711bc3-c0f7-4382-87c2-dbc0d4a569a7" />

# PART C - IDENTIFY ANOTHER CLOUDTRAIL EVENT
# Step 5: Select Another Event
Return to CloudTrail → Event history.
Select another event.
Open its details.
Record the important fields.
The second event selected was:

AutomatedDefaultVpcCreation

This event is associated with Amazon EC2 and represents automated creation of the default VPC infrastructure.

<img width="713" height="296" alt="image" src="https://github.com/user-attachments/assets/62dcdd2d-b61c-4016-b6c2-8c08b92b9bbf" />

# Step 6: Analyze the Second Event


<img width="532" height="422" alt="image" src="https://github.com/user-attachments/assets/f953e2ec-96f4-4c1a-9122-94fa22902bdd" />

# PART D - COMPARE THE EVENTS
# Step 7: Prepare the Audit Comparison
The two CloudTrail events were compared as follows

<img width="723" height="507" alt="image" src="https://github.com/user-attachments/assets/548963a3-d0c5-4654-963c-e529f1aa0d79" />

# PART E - SECURITY AUDIT ANALYSIS
# Step 8: Identify Who, What, When and Where
# Event 1 — CreateBucket

<img width="461" height="270" alt="image" src="https://github.com/user-attachments/assets/2165b0aa-95ee-42ba-ada7-4abab2409188" />

# Event 2 — AutomatedDefaultVpcCreation
<img width="708" height="297" alt="image" src="https://github.com/user-attachments/assets/d1add95e-ddc3-415f-acc3-3528770073ce" />

# Step 9: Final Audit Table
<img width="721" height="410" alt="image" src="https://github.com/user-attachments/assets/762fa8fe-4312-40e0-819b-408b7f9d4621" />

# RESULT
The cloud activities in AWS were successfully audited using AWS CloudTrail Event History. Two different AWS events, CreateBucket and AutomatedDefaultVpcCreation, were examined and compared based on event time, user identity, event name, event source, AWS Region, read-only status, and error status.

The experiment demonstrated how AWS CloudTrail provides an audit trail for monitoring, accountability, security auditing, and investigation of cloud activities.
