### 2. GuardDuty

- Generate sample-findings using AWS Cli.
- Review the finding and identify:
  - Threat type
  - Affected resources
  - Recommended action
- And create a report on 2 of the findings of your choice. (report should contain all the relevant informations)

**_Answer:_**

- Used the aws cli to generate sample findings for GuardDuty.

`aws guarduty list-detectors` was used to list the detectors.

![alt text](image.png)

`aws guardduty list-findings --detector-id <detector-id>` was used to list all the findings.

![alt text](image-1.png)

`aws guardduty get-findings --detector-id <detector-id> --finding-ids <finding-id>` was used to get the details of a specific finding.

#### First finding Report:

![alt text](image-2.png)

![alt text](image-4.png)

![alt text](image-5.png)

1. **_Title_**:
   A container escape runc was detected in EC2 instance i-99999999.

2. **_Finding Type:_**
   PrivilegeEscalation:Runtime/RuncContainerEscape

3. **_Severity:_**
   8.0 (High)

4. **_Description:_**
   The process GeneratedFindingProcessName in EC2 instance i-99999999 has modified the runc binary located at GeneratedFindingPath.

5. **_Threat Type:_**
   The threat type is related to a runtime container escape, specifically through the runc binary. The runc binary is an important component for running containers, and any modification to it can lead to privilege escalation or unauthorized access to the host system.

6. **_Affected Resources:_**

- **Instance ID:** i-99999999
- **Instance Type:** m3.xlarge
- **Availability Zone:** generated-az-1a
- **Public IP:** 198.51.100.0
- **Private IP:** 10.0.0.1

**_A container escape typically occurs when a container process exploits a vulnerability in the container runtime (like runc) to gain access to the host system._**

7. **_Evidence:_**

**_The process that caused the container escape was `GeneratedFindingProcessName`, and it modified the runc binary at `GeneratedFindingPath`._**

---

#### Second finding Report:

![alt text](image-6.png)

![alt text](image-7.png)

1. **_Title:_**
   An API commonly used in resource discovery was used to access a bucket from an IP address on a custom threat list.

2. **_Finding Type:_**
   Recon:EC2/NetworkPortUnusual

3. **_Severity:_**
   7.5 (High)

4. **_Description:_**
   Unauthorized actors have used an API commonly employed for resource discovery to access an S3 bucket from an IP address listed on a custom threat list. This activity suggests an attempt to gather information about Amazon S3 buckets and objects to tailor further attacks.

5. **_Threat Type:_**
   The threat type is related to Reconnaissance and Information Gathering. Attackers are attempting to discover information about your Amazon S3 buckets and objects using APIs.

6. **_Affected Resources:_**

```
S3 Buckets Accessed:

Example Bucket 1:

ARN: arn:aws:s3:::example-bucket1

Public Access: NOT_PUBLIC

Encryption: SSEAlgorithm (KMS Key ARN: arn:aws:kms:us-west-2:123456789012:key/abcd1234-5678-90ab-cdef-1234567890a1)
```

7. **_Evidence:_**
   The activity was detected through an API that is used to discover resources, which could indicate an attempt by attackers to map out the S3 buckets and gather intelligence on them.

---

### 4. WAF

- Deploy the developed application
- Attach the `DemoWebACL` with appropriate free rule.
- Simulate SQLi, XSS and other attacks via different tools and test inputs
- View logs and blocked requests

**_Answer:_**

- Deployed the developed application on an EC2 instance.

![alt text](image-10.png)

- Tried to simulate XSS attack using the `<img src="xss.png" onerror=alert(1) />` payload.

![alt text](image-8.png)

- The payload triggered an alert and it wasn't blocked.

![alt text](image-9.png)

- Attached the `DemoWebACL` with appropriate free rule which was already created by dai.

![alt text](image-15.png)

![alt text](image-16.png)

- It included rules for SQLi, XSS, and other attacks.

![alt text](image-17.png)

- Added the WAF to the application load balancer which I created for the application deployed in ECS.

![alt text](image-18.png)

- The WAF was successfully attached to the ALB.

![alt text](image-11.png)

- Simulated the XSS attack again using the same payload but this time it was blocked by the WAF and a 426 response error was returned.

![alt text](image-12.png)

---

### 5. Build a "Security Monitoring Pipeline":

- Aggregate findings of all 3 services into Security Hub
- Create EventBridge rules for automatic remediation and alerting
- Write a report:
  - Number of findings
  - Severity distribution
  - Actions taken

**_Answer:_**

![alt text](image-19.png)

![alt text](image-21.png)

![alt text](image-22.png)

![alt text](image-23.png)
