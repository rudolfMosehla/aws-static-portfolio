# AWS Static Portfolio

A personal portfolio page hosted on AWS: a **private Amazon S3 bucket** served securely through **Amazon CloudFront** using Origin Access Control (OAC).

**Live site:** https://d2olwa21j9112k.cloudfront.net

## Why I built it

After passing the AWS Certified Cloud Practitioner exam (CLF-C02) in November 2026, I wanted to apply what I learned instead of only reading about it. The goal: host a fast, secure static site as cheaply as possible, without making the storage bucket public.

## Architecture

```
Visitor
   |
   v
Amazon CloudFront (HTTPS, edge locations)
   |   Origin Access Control (OAC):
   |   only CloudFront may read the bucket
   v
Amazon S3 (private bucket, index.html)

```

| Service | Role |
|---|---|
| Amazon S3 | Stores `index.html`. Block Public Access stays ON. |
| Amazon CloudFront | Serves the site over HTTPS from edge locations and caches it. |
| Origin Access Control | Lets only this CloudFront distribution read the bucket. |
| IAM | An IAM user with MFA does the work. The root user is not used day to day. |
| AWS Budgets | Cost alert so a mistake can't turn into a surprise bill. |

## What I did

1. Set up an IAM group (`Admins`) and an IAM user with MFA, and stopped using the root user.
2. Created a private S3 bucket and uploaded `index.html`.
3. Created a CloudFront distribution with the S3 bucket as origin, using OAC, and set `index.html` as the default root object.
4. Left AWS WAF off (see below) and tested the live site.

## Problems I hit and what I learned

- **Sign-in "Bad request":** I typed my email into the account ID field. IAM users sign in with the 12-digit account ID (or alias) plus the IAM user name, not an email.
- **WAF cost trap:** The CloudFront setup wizard enables AWS WAF by default, which adds monthly charges. A static personal page doesn't need it, so I turned it off. CloudFront still includes AWS Shield Standard DDoS protection for free.
- **Private bucket:** Instead of making the bucket public, I used Origin Access Control so only CloudFront can read it. This is the recommended approach and follows least privilege.

## Cost

Pay-as-you-go CloudFront and a single small S3 object. A page this small stays within the CloudFront monthly free allowance.


Checked the Billing page after launch: estimated bill USD 0.00

## What's next

- Rebuild this with infrastructure as code (CloudFormation or Terraform).
- Add a GitHub Actions deploy to S3 and a CloudFront cache invalidation.
- Next projects: an EC2 web server over SSH, then a serverless to-do app (Lambda, API Gateway, DynamoDB).

## Author

Rudolf Mosehla: [GitHub](https://github.com/rudolfMosehla) | [LinkedIn](https://www.linkedin.com/in/rudolf-mosehla-741574101)
