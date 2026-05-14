
# AWS Static Website Hosting using Amazon S3

## Objective
The objective of this assignment is to host a static website using Amazon S3 and make it publicly accessible through a website URL.

---

## Technologies Used
- Amazon Web Services (AWS)
- Amazon S3
- HTML

---

## Steps Performed

### 1. Created a Static Webpage
Created an `index.html` file containing a simple HTML webpage.

### 2. Created an S3 Bucket
Created an S3 bucket named:

rimi-static-website-2026

### 3. Uploaded Website Files
Uploaded the `index.html` file into the S3 bucket.

### 4. Enabled Static Website Hosting
Enabled static website hosting from the bucket properties and set:

- Index document: `index.html`

### 5. Configured Public Access
Disabled block public access settings and added a bucket policy to allow public read access.

---

## Bucket Policy Used

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": ["s3:GetObject"],
      "Resource": ["arn:aws:s3:::rimi-static-website-2026/*"]
    }
  ]
}