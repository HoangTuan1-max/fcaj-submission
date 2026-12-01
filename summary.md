# Seller Photo QC: project summary

Seller Photo QC is a serverless web app on AWS that checks product photos against Shopee's listing rules, fixes mechanical problems and checks the fix again. It runs in one Region, ap-southeast-2 (Sydney). I built it as my individual FCAJ workshop project.

- Live demo: https://d3fe1ykemmnhkq.cloudfront.net/ (sign-in required; new users can create a free account on the sign-in page)
- Report (Workshop link): https://hoangtuan1-max.github.io/fcaj-report/
- Source code: https://github.com/HoangTuan1-max/seller-photo-qc
- [Recorded demo](https://youtu.be/C3fE2VKItGI)

## Problem Statement

Shopee has mandatory rules and quality guidelines for product images, but they are spread over several pages and use different numbers. For example, the mandatory listing rule asks for a real product photo where the product covers at least 40% of the image, while the cover-photo guide suggests at least 70%. Typical mistakes are blurry photos, a product that is too small, a cluttered background, a wrong aspect ratio, and above all phone numbers, links or Zalo names written on the image (these count as contact information and are forbidden). Photos taken with a phone can also carry GPS coordinates in their EXIF data, which can reveal the seller's home address.

I built Seller Photo QC so a seller can check up to nine photos together, see which rule each photo triggered and spot duplicates across the batch.

## Proposed Solution

A web app where a seller signs in, uploads up to 9 photos of one product (JPEG or PNG, at most 5 MB each), chooses the category and the aspect ratio for the non-cover photos (1:1 or 3:4; the cover photo is always 1:1), and receives a Pass / Warning / Error table. Findings explain the rule and how to address it. Size, aspect ratio and sharpness findings also report measurements.

**What it checks.** 13 checks (R01–R13) combining Shopee guidance with upload limits, image-quality heuristics and seller privacy checks: file format and transparency, number of photos, resolution, aspect ratio, sharpness, darkness, cover-photo background, product area (per photo and per batch), contact information and off-platform trading text read from the image, prohibited content, duplicate photos in the batch, GPS in EXIF, and print resolution. Amazon Rekognition only reads text (DetectText) and moderates content (DetectModerationLabels); the rules and the measurements decide whether a photo has a problem.

**What it fixes.** Only mechanical problems (aspect ratio, product too small in the cover photo, GPS in EXIF), in one of three ways: crop around the product, pad the borders with the background colour, or remove the GPS data. Crops are checked on the resulting JPEG. For padding, the worker recalculates geometry and keeps findings about the original content. It reuses the existing Rekognition results. The fixed copy is then evaluated and shown as "fix passed" or "fix not passed". Blur, overlaid text and dark photos are not fixed automatically; each comes with advice. The seller can also rename a batch, rename or delete a photo, and reopen earlier batches.

**AWS services.**
- Amazon CloudFront and Amazon S3 serve the static web app; the bucket is private and only CloudFront can read it (Origin Access Control); CloudFront adds security headers.
- Amazon Cognito (managed login, authorization code with PKCE) handles sign-in; Amazon API Gateway (HTTP API) validates the JWT and throttles requests (10 requests per second).
- Three AWS Lambda functions: `create_session`, `get_session` and `check_image` (Python 3.13).
- Amazon S3 (images): originals in `uploads/` (deleted after 1 day), fixed copies in `fixed/` and thumbnails in `thumbs/` (deleted after 7 days).
- Amazon SQS with a dead-letter queue decouples uploads from processing; Amazon DynamoDB (on-demand, with TTL) stores sessions, results and the Rekognition cache.
- Amazon Rekognition reads text and moderates content.
- Amazon CloudWatch (logs, custom metrics, 4 alarms, 1 dashboard) with Amazon SNS email alerts; AWS CloudTrail event history; AWS IAM (one least-privilege role per Lambda); AWS Budgets.
- AWS SAM and AWS CloudFormation, run from AWS CloudShell, manage the application stack. The packaging bucket and account budget are managed separately.

I used managed services and did not need to create a VPC for the application.

## End-to-End Workflow

The numbers match the arrows in the architecture diagram (`architecture.xml`).

1. The seller opens the web app through CloudFront over HTTPS (default *.cloudfront.net domain).
2. CloudFront reads the static files from the private S3 web bucket through Origin Access Control and caches them at the edge.
3. The seller signs in on Cognito managed login (authorization code + PKCE) and receives a JWT.
4. The web app calls `POST /sessions` with the JWT. API Gateway validates it against Cognito; `create_session` saves the session (META) in DynamoDB and returns one presigned POST per image.
5. The browser uploads each image straight to S3 `uploads/` (JPEG or PNG, at most 5 MB, link valid 5 minutes). It also loads thumbnails and fixed copies from S3 through presigned GET links.
6. S3 sends an ObjectCreated event (`uploads/` prefix only) to SQS.
7. SQS invokes `check_image` (batch size 1, at most 2 at a time); it reads META and the original image. After 3 failed receives the image is marked ERROR and the message moves to the dead-letter queue.
8. `check_image` looks up the SHA-256 cache in DynamoDB; on a miss it calls Rekognition DetectText and DetectModerationLabels and caches the answer for 7 days.
9. Mechanical fixes (crop, pad, GPS removal) are applied; the fixed copy and a thumbnail are saved to S3 `fixed/` and `thumbs/`, and the fixed copy is checked again.
10. Each image result is written to DynamoDB once.
11. The web app calls `GET /sessions/{id}` (and `PATCH` or `DELETE` to rename a batch, or rename or delete a photo). `get_session` reads DynamoDB, runs the batch checks (duplicates, consistency), signs 5-minute download links and removes the files of a deleted photo from S3.
12. Lambda logs and metrics, plus API Gateway and SQS metrics, feed four CloudWatch alarms (worker errors, dead-letter queue not empty, API 5xx errors, slow runs); alarms email the developer through SNS.
13. AWS Budgets emails the developer when cost crosses the threshold.
14. The developer runs `sam deploy` in AWS CloudShell; CloudFormation creates (and later deletes) the whole stack.

## Additional (Optional)

**Well-Architected pillars.**
- Operational excellence: the SAM template defines the application stack and a CloudShell script deploys it; a smoke test runs after each deploy; a CloudWatch dashboard, 4 alarms and SNS email show problems early.
- Security: Cognito sign-in with a JWT authorizer; one least-privilege IAM role per Lambda; no access keys; private encrypted S3 buckets, TLS only; CloudFront OAC and security headers; uploads limited to one key, JPEG/PNG, at most 5 MB, 5 minutes; API throttling.
- Reliability: managed multi-AZ services; SQS allows up to 3 receives for a failing message, then the dead-letter queue keeps it 14 days; each result is written once per image.
- Performance efficiency: event-driven (S3, SQS, Lambda) with up to 2 workers in parallel; a SHA-256 cache avoids repeat Rekognition calls; images sent to Rekognition are at most 2048 px; CloudFront caches the web files.
- Cost optimization: pay per use; originals are deleted after 1 day, fixed copies and thumbnails after 7 days, DynamoDB items by TTL; AWS Budgets alert.

**Testing.** I ran the automated test suite against package 6m, the version running on the live demo, on Windows. All 182 tests passed. The sharpness threshold was tuned with 9 real photos. The deployed web app was tested with two batches (12 photos): checking, fixing, renaming, deleting and history all worked. Account creation by a new user and access between two accounts were not tested.

**Known limits of version 1.** On a pale product against a pale background, the crop can mistake a darker label for the whole product. Compare the crop with the original before listing. The system does not check the language of text in the photo, copyright or trademarks, whether the photo was taken by the seller, Shopee Mall watermark rules, or logos without text. "Pass" means the photo passes a checklist built from Shopee's documents, not that Shopee has approved it.

## Cost

The demo month below is estimated from AWS public prices for the Sydney Region. The real-use month is in AWS Pricing Calculator: https://calculator.aws/#/estimate?id=e4e7b3e5de267c5990312b2901e8dc262bc5e02f (export: `pricing-calculator.csv`).

**Demo volume assumption:** about 30 sessions of 9 photos plus about 210 evaluation photos, roughly 500 photos in the month, two Rekognition calls per photo (the fixed copy is not sent again), about 10 users.

| Service | Estimate per month |
| --- | --- |
| Amazon Rekognition (about 1,000 calls, 0.0012 USD per photo per API in Sydney) | about 1 USD |
| AWS Lambda (about 500 runs, 3 s, 2 GB) | about 0 USD (within the free level) |
| Amazon API Gateway (HTTP API, about 3,000 requests) | under 0.01 USD |
| Amazon S3 (under 1 GB, auto-deleted) | under 0.1 USD |
| Amazon DynamoDB, SQS, CloudFront, SNS, Cognito | about 0 USD |
| Amazon CloudWatch (custom metrics, 4 alarms, 1 dashboard) | 0 to 1 USD |
| **Total, demo month** | **about 1 to 3 USD** |

**Estimated monthly cost (AWS Pricing Calculator):** 200 shops checking 50 photos each per month (10,000 photos) cost about 28 USD per month (336.60 USD for 12 months), about 0.003 USD per photo. Rekognition is 24 USD (20,000 calls), CloudWatch 3.47 USD (10 custom metrics, 4 alarms, 1 dashboard, logs) and every other service is under 1 USD; Lambda, CloudFront, Cognito and SNS stay inside their free tiers. The calculator does not subtract the CloudWatch free tier (10 metrics, 10 alarms), so the real bill is closer to 25 USD.

The account has 200 USD of credit valid for 3 months. AWS Budgets is set to 10 USD per month with email alerts at 50%, 80% and 100%. The cache avoids repeated Rekognition calls; without it each re-run of the 210 evaluation photos would cost about 0.4 USD more.
