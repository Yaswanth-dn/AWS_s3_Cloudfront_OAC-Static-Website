# AWS_s3_Cloudfront_OAC-Static-Website
Static Website Hosting on AWS S3 and CloudFront using Terraform | Infrastructure as Code (IaC)
# Static Website Hosting on AWS using Terraform, S3 & CloudFront

## Project Overview

This project demonstrates how to host a static website on **Amazon S3** and deliver website content globally using **Amazon CloudFront**.

The entire AWS infrastructure is provisioned and managed using **Terraform (Infrastructure as Code)**.

The S3 bucket is kept private, and CloudFront accesses the website files securely using **Origin Access Control (OAC)**.

### Technologies Used

- AWS S3
- AWS CloudFront
- CloudFront Origin Access Control (OAC)
- AWS IAM and S3 Bucket Policy
- Terraform
- HTML
- CSS
- JavaScript
- Git and GitHub

---

## Architecture Diagram

```text
                 Website Visitor
                       |
                       |
                       v
                HTTPS Request
                       |
                       v
              CloudFront Distribution
                       |
                       |
                Cache Behaviour
                       |
                       v
              Origin Access Control
                    (OAC)
                       |
                       | Signed Request
                       | (AWS SigV4)
                       v
                Private S3 Bucket
                       |
          +------------+------------+
          |            |            |
          v            v            v
       index1.html   style.css   script.js
                       |
                       v
                 Website Content
```

---

## How the Architecture Works

### 1. User Request

A user opens the CloudFront distribution URL in a browser.

Example:

```text
https://d123456789.cloudfront.net
```

The browser sends an HTTPS request to CloudFront.

### 2. CloudFront Distribution

CloudFront receives the incoming request.

It checks whether the requested website content is already available in its cache.

- If content is available in the cache, CloudFront serves it directly.
- If content is not available, CloudFront requests it from the S3 origin.

### 3. Origin Access Control (OAC)

OAC provides secure communication between CloudFront and the private S3 bucket.

CloudFront signs its requests using AWS Signature Version 4 (SigV4).

### 4. S3 Bucket

The S3 bucket stores all static website files:

- HTML files
- CSS files
- JavaScript files
- Images
- Icons

The bucket is private. Public access is blocked.

### 5. S3 Bucket Policy

The bucket policy grants permission to the CloudFront service principal to perform:

```text
s3:GetObject
```

The policy uses the CloudFront distribution ARN in the `AWS:SourceArn` condition.

This ensures that the configured distribution is authorized to access the S3 objects.

### 6. Response to User

S3 returns the requested object to CloudFront.

CloudFront caches the content according to its cache configuration and delivers the response to the user's browser over HTTPS.

---

## Project Folder Structure

```text
Static-Website/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── providers.tf
├── terraform.tf
├── .gitignore
├── README.md
│
└── www/
    ├── index1.html
    ├── style.css
    ├── script.js
    │
    ├── images/
    │   ├── logo.svg
    │   └── blog-1.jpg
    │
    └── icons/
        └── avatar-3.png
```

---

# Terraform Implementation

## Step 1: Configure Terraform Provider

Create `providers.tf`.

```hcl
provider "aws" {
  region = "ap-south-1"
}
```

AWS credentials should be configured using AWS CLI or an appropriate IAM role.

## Step 2: Define Terraform Variables

Create `variables.tf`.

```hcl
variable "bucket_name" {
  description = "Globally unique S3 bucket name"
  type        = string

  default = "static-website-dec-2026"
}

variable "website_directory" {
  description = "Directory containing static website files"
  type        = string

  default = "www"
}
```

Make sure the bucket name is globally unique and contains only lowercase letters, numbers, and valid separators.

## Step 3: Create the S3 Bucket

```hcl
resource "aws_s3_bucket" "static-website" {
  bucket = var.bucket_name
}
```

This resource creates the S3 bucket that stores the static website files.

## Step 4: Configure CloudFront Origin Access Control

```hcl
resource "aws_cloudfront_origin_access_control" "cf_to_s3_oac" {
  name                              = "cf_to_s3_oac"
  description                       = "Permission to read S3 files"

  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}
```

OAC securely connects CloudFront to the private S3 bucket.

## Step 5: Upload Website Files to S3

First, define local values and MIME types.

```hcl
locals {
  website_files = fileset(var.website_directory, "**")

  origin_id = "S3-${aws_s3_bucket.static-website.id}"

  mime_types = {
    html = "text/html"
    css  = "text/css"
    js   = "application/javascript"
    png  = "image/png"
    jpg  = "image/jpeg"
    jpeg = "image/jpeg"
    svg  = "image/svg+xml"
    json = "application/json"
    ico  = "image/x-icon"
  }
}
```

Upload the website files:

```hcl
resource "aws_s3_object" "website_files" {
  for_each = local.website_files

  bucket = aws_s3_bucket.static-website.id
  key    = each.value

  source = "${var.website_directory}/${each.value}"

  etag = filemd5(
    "${var.website_directory}/${each.value}"
  )

  content_type = lookup(
    local.mime_types,
    try(reverse(split(".", each.value))[0], ""),
    "application/octet-stream"
  )
}
```

### Explanation

- `fileset()` identifies all files inside the website directory.
- `for_each` creates an S3 object for every website file.
- `key` specifies the object name in S3.
- `source` specifies the local file path.
- `filemd5()` helps Terraform detect file content changes.
- `content_type` specifies the MIME type of each uploaded file.

## Step 6: Block Public Access to S3

```hcl
resource "aws_s3_bucket_public_access_block" "static-website_block" {
  bucket = aws_s3_bucket.static-website.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

This configuration prevents public access to the S3 bucket.

## Step 7: Create CloudFront Distribution

```hcl
resource "aws_cloudfront_distribution" "s3_distribution" {

  origin {
    domain_name = aws_s3_bucket.static-website.bucket_regional_domain_name

    origin_access_control_id = aws_cloudfront_origin_access_control.cf_to_s3_oac.id

    origin_id = local.origin_id
  }

  enabled         = true
  is_ipv6_enabled = true

  default_root_object = "index1.html"

  default_cache_behavior {
    allowed_methods = ["GET", "HEAD"]
    cached_methods  = ["GET", "HEAD"]

    target_origin_id = local.origin_id

    forwarded_values {
      query_string = false

      cookies {
        forward = "none"
      }
    }

    viewer_protocol_policy = "redirect-to-https"

    min_ttl     = 0
    default_ttl = 3600
    max_ttl     = 86400
  }

  price_class = "PriceClass_200"

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  viewer_certificate {
    cloudfront_default_certificate = true
  }

  tags = {
    Environment = "production"
  }
}
```

### Important Configuration

- `origin`: S3 bucket is the origin of CloudFront.
- `origin_access_control_id`: Connects CloudFront with OAC.
- `default_root_object`: Specifies the default HTML page.
- `allowed_methods`: Allows GET and HEAD requests.
- `redirect-to-https`: Redirects HTTP requests to HTTPS.
- `default_ttl`: Defines the default cache duration.
- `cloudfront_default_certificate`: Enables HTTPS using the default CloudFront domain.

## Step 8: Configure S3 Bucket Policy

```hcl
resource "aws_s3_bucket_policy" "allow_cloudfront_access" {

  bucket = aws_s3_bucket.static-website.id

  depends_on = [
    aws_s3_bucket_public_access_block.static-website_block
  ]

  policy = jsonencode({

    Version = "2012-10-17"

    Statement = [
      {
        Sid    = "AllowCloudFrontAccess"
        Effect = "Allow"

        Principal = {
          Service = "cloudfront.amazonaws.com"
        }

        Action = [
          "s3:GetObject"
        ]

        Resource = "${aws_s3_bucket.static-website.arn}/*"

        Condition = {
          StringEquals = {
            "AWS:SourceArn" = aws_cloudfront_distribution.s3_distribution.arn
          }
        }
      }
    ]
  })
}
```

This policy allows the CloudFront distribution to read objects from the S3 bucket.

It does not make the S3 bucket publicly accessible.

## Step 9: Configure Terraform Outputs

Create `outputs.tf`.

```hcl
output "s3_bucket_name" {
  description = "S3 bucket name"

  value = aws_s3_bucket.static-website.id
}

output "cloudfront_domain_name" {
  description = "CloudFront distribution URL"

  value = aws_cloudfront_distribution.s3_distribution.domain_name
}

output "cloudfront_distribution_id" {
  description = "CloudFront distribution ID"

  value = aws_cloudfront_distribution.s3_distribution.id
}
```

---

# Deployment Steps

## Step 1: Configure AWS CLI

Configure your AWS credentials.

```bash
aws configure
```

Provide:

- AWS Access Key ID
- AWS Secret Access Key
- Default region: `ap-south-1`
- Output format: `json`

Verify your AWS identity:

```bash
aws sts get-caller-identity
```

## Step 2: Initialize Terraform

```bash
terraform init
```

Downloads the required Terraform providers and initializes the working directory.

## Step 3: Validate Terraform Configuration

```bash
terraform validate
```

Checks the Terraform configuration for syntax and configuration errors.

## Step 4: Format Terraform Code

```bash
terraform fmt
```

Formats the Terraform files.

## Step 5: Review the Execution Plan

```bash
terraform plan
```

Displays the AWS resources Terraform plans to create.

Review the plan before applying it.

## Step 6: Create AWS Infrastructure

```bash
terraform apply
```

Type `yes` when Terraform asks for confirmation.

Terraform provisions:

1. S3 bucket
2. CloudFront OAC
3. S3 website objects
4. S3 public access block
5. CloudFront distribution
6. S3 bucket policy

**Note:** CloudFront distribution creation can take several minutes. AWS account verification may be required before creating CloudFront resources.

## Step 7: Get CloudFront URL

After successful deployment:

```bash
terraform output cloudfront_domain_name
```

Open the returned URL in your browser.

Example:

```text
https://d123456789.cloudfront.net
```

Your static website should load through CloudFront.

---

# Testing and Verification

### 1. Verify S3 Bucket

Open AWS Console → S3 → Your bucket.

Verify that website files are uploaded.

### 2. Verify S3 Public Access

Check that Block Public Access is enabled.

Direct access to S3 objects should not be publicly available.

### 3. Verify CloudFront

Open AWS Console → CloudFront → Distributions.

Verify:

- Distribution status
- Origin configuration
- OAC configuration
- Default root object
- HTTPS redirect policy

### 4. Verify Website

Open the CloudFront distribution URL.

Check:

- HTML page loads correctly.
- CSS styling works.
- JavaScript works.
- Images and icons load correctly.
- HTTPS is enabled.

### 5. Verify S3 Object Access

Try accessing an S3 object directly using its public URL.

Expected result: Access Denied.

Then access the same website through CloudFront.

Expected result: Website content loads successfully.

---

# Important Concepts Learned

| AWS / Terraform Concept | Purpose |
|---|---|
| S3 Bucket | Stores static website files |
| S3 Object | Represents an uploaded file |
| CloudFront | Global content delivery network |
| CloudFront Origin | Source from which CloudFront fetches content |
| OAC | Secures CloudFront-to-S3 access |
| SigV4 | Signs AWS API requests |
| Bucket Policy | Controls access to S3 objects |
| Public Access Block | Prevents public bucket access |
| MIME Type | Identifies the type of website file |
| fileset() | Finds files in a local directory |
| for_each | Creates multiple resources from a collection |
| filemd5() | Helps detect file content changes |
| Terraform Output | Displays deployment information |

---

# Troubleshooting

### Issue 1: CloudFront Access Denied During Creation

Example:

```text
AccessDenied:
Your account must be verified before you can add new CloudFront resources.
```

Possible resolution:

- Contact AWS Support.
- Request AWS account verification.
- Retry Terraform deployment after AWS resolves the restriction.

This is an AWS account verification issue, not necessarily a Terraform configuration error.

### Issue 2: CloudFront Returns 403

Check:

- S3 bucket policy.
- CloudFront distribution ARN in `AWS:SourceArn`.
- OAC configuration.
- S3 object permissions.
- Whether the requested object exists.

### Issue 3: Website Returns 403 for Root URL

Check the CloudFront default root object.

For this project:

```hcl
default_root_object = "index1.html"
```

Make sure the corresponding object exists in S3.

### Issue 4: CSS or Images Are Not Loading

Check:

- Correct file paths in HTML.
- S3 object keys.
- MIME types.
- CloudFront cache.

After changing website files, invalidate CloudFront cache if necessary.

---

# Cleanup: Destroy AWS Resources

To avoid unnecessary AWS charges, destroy the infrastructure when the project is no longer needed.

Run:

```bash
terraform destroy
```

Review the resources and type:

```text
yes
```

Terraform will remove the resources managed by the configuration.

**Important:** If S3 objects exist, Terraform may not be able to delete the bucket unless it is empty. Make sure the bucket is empty before destroying it, or configure the bucket for safe object cleanup.

---

# Project Learning Outcomes

By completing this project, I learned:

- How to host a static website using Amazon S3.
- How to configure CloudFront as a CDN.
- How to secure an S3 bucket using CloudFront OAC.
- How to configure S3 bucket policies.
- How to block public access to S3.
- How to upload multiple website files using Terraform.
- How to provision AWS infrastructure using Infrastructure as Code.
- How to configure HTTPS and CloudFront caching.
- How to troubleshoot AWS deployment issues.

---

## Future Improvements

- Configure a custom domain using Route 53.
- Configure an SSL certificate using AWS Certificate Manager.
- Automate website deployment using GitHub Actions.
- Add CloudFront cache invalidation to the deployment pipeline.
- Separate Terraform configuration into reusable modules.
- Configure remote Terraform state using S3 and state locking.

---

## Author

**Yaswanth**

GitHub: [Yaswanth-dn](https://github.com/Yaswanth-dn)

## Project Summary

A secure static website hosting solution built using Amazon S3, Amazon CloudFront, Origin Access Control, and Terraform.

**Infrastructure as Code | AWS | Terraform | CDN | Secure Static Website Hosting**
