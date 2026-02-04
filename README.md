IAM Least-Privilege Access Project

Overview

Policies demonstrate knowledge on how to design and apply least-privilege IAM policies for a cloud workload. The goal was to securely grant an IAM user access to a specific AWS service while preventing unnecessary permissions.

Objectives
- Create a custom IAM policy
- Grant access to only required AWS actions
- Avoid the use of broad, managed policies
- Apply security best practices

AWS Services Used
- AWS Identity and Access Management (IAM)
- Amazon S3 (access scope)

Implementation Summary

- Created an IAM user for programmatic access
  
- Defined a custom IAM policy allowing limited S3 actions
  
- Attached the policy directly to the user

- Verified permissions using AWS CLI

- Confirmed denied actions were blocked as expected

Example IAM Policy
json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::example-bucket"
    },
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
Key Takeaways

  - Showed knowledge on how to write and test custom IAM policies

  - Improved understanding of AWS security best practices

Possible Future Improvements:

- Convert policy management to Terraform

- Add IAM roles and trust relationships

- Integrate with CloudTrail for traffic logging

More projects on my portfolio page! 

https://github.com/JakeNS-Cloud/JakeNS-Portfolio
