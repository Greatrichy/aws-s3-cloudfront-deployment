# AWS Static Website Deployment & CloudFront CDN

## 🎯 Objective
To provision a general-purpose Amazon S3 bucket for static website hosting, implement secure bucket policies for public access, and enhance global content delivery using Amazon CloudFront.

## 🛠️ Tools Used
* Amazon S3 (Storage, Static Hosting, SSE-S3 Encryption)
* Amazon CloudFront (Content Delivery Network, HTTPS)
* AWS IAM (Bucket Policies)
* Git & GitHub (Version Control)
* HTML/CSS/JavaScript

## 📝 Step-by-Step Process

### 1. S3 Bucket Provisioning
* Created a globally unique S3 bucket with Block Public Access disabled.
* Enabled Server-Side Encryption (SSE-S3) for data at rest.
* Activated Static Website Hosting specifying `index.html` as the root object.
* Uploaded responsive HTML, CSS, and JS assets.
* Implemented a custom JSON Bucket Policy to grant `s3:GetObject` permissions for public read access.

### 2. CloudFront CDN Enhancement
* Provisioned a CloudFront Distribution pointing to the S3 Origin.
* Configured Viewer Protocol Policy to enforce `Redirect HTTP to HTTPS` for enhanced security.
* Set the Default Root Object to `index.html`.

## 📸 Screenshots
*(<img width="1345" height="325" alt="image" src="https://github.com/user-attachments/assets/4320434c-425b-42b5-9aac-55074438addf" />
)*

*(<img width="1334" height="452" alt="image" src="https://github.com/user-attachments/assets/7d944300-49ba-423b-a430-b1d35d7d9be6" />
)*

## 💡 Key Observations & S3 vs. CloudFront Comparison
Hosting directly on S3 provides a functional, low-cost endpoint, but it lacks SSL/TLS (HTTPS) encryption out of the box and serves content from a single geographic region. By wrapping the S3 bucket with Amazon CloudFront, the website instantly gained HTTPS encryption and is now cached at Edge Locations globally. This significantly reduces latency for end-users and demonstrates a production-ready architectural standard.

**Created:** March 4, 2026  
**For:** M2SV Technologies Assignment 2  
**Student:** Richard Cobbinah  
**Version:** 1.0 - Production Ready

---

**YOU'RE 95% DONE! Just add your photos and deploy! 🚀**
