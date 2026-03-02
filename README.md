🚀 Completed My First Internship Task at Maincrafts Technology!

Excited to share that I have successfully completed my first task during my internship at Maincrafts Technology 🎉

📌 Task Title:
"Host a Static Portfolio on AWS S3 + Serve via CloudFront (HTTPS)"

🔧 What I Did:

Created a static portfolio website (HTML, CSS, assets)

Hosted the website using AWS S3 Static Website Hosting

Configured Bucket Policies & s3:GetObject permissions

Adjusted Block Public Access settings

Set up a CloudFront Distribution

Enabled HTTP → HTTPS redirection

Configured Minimum TLS version for secure communication

Verified secure HTTPS access 🔒

🌐 Successfully deployed and accessed the website securely over HTTPS using CloudFront.

This task helped me understand:

AWS S3 configuration

CloudFront CDN setup

Security best practices (HTTPS, TLS, permissions)

Real-world cloud deployment workflow

Grateful to Maincrafts Technology for the learning opportunity and hands-on exposure to cloud deployment 🚀

Looking forward to learning more and building more real-world projects!

#AWS #CloudComputing #CloudFront #S3 #Internship #WebDevelopment #Learning #DevOps #HTTPS

If you want, I can also:

Make it shorter (more attractive version)

Make it more technical

Or make it more beginner-friendly

Just tell me the tone you want 👍

made a readme file also with all the concepts and commands used so that i can add on github also 

Here is a complete README.md file you can copy and paste into your GitHub repository.

🚀 Host a Static Portfolio on AWS S3 + Serve via CloudFront (HTTPS)
📌 Project Overview

This project demonstrates how to host a static portfolio website using Amazon S3 and serve it securely over HTTPS using CloudFront.

The objective was to understand real-world cloud deployment including permissions, security, CDN configuration, and HTTPS setup.

🛠️ Tech Stack

HTML5

CSS3

AWS S3 (Static Website Hosting)

AWS CloudFront (CDN)

HTTPS / TLS

Git & GitHub

📂 Project Structure
.
├── index.html
├── styles.css
├── assets/
└── README.md
⚙️ Step-by-Step Implementation
1️⃣ Create Project Locally

Created static files:

index.html

styles.css

assets/ folder

2️⃣ Initialize Git Repository
git init
git add .
git commit -m "Initial commit"

(Optional) Push to GitHub:

git remote add origin https://github.com/your-username/repo-name.git
git branch -M main
git push -u origin main
3️⃣ Create S3 Bucket

Bucket name: yourname-portfolio

Region: (example) ap-south-1

Enable Static Website Hosting

Index document: index.html

4️⃣ Adjust Block Public Access

S3 → Permissions → Block Public Access

Uncheck:

Block all public access

Save changes.

5️⃣ Add Bucket Policy (Allow Public Read)
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    }
  ]
}
6️⃣ Upload Website Files to S3

Using AWS Console
OR using CLI:

aws s3 sync . s3://your-bucket-name
7️⃣ Test S3 Website Endpoint
http://your-bucket-name.s3-website-region.amazonaws.com

Ensure the website loads successfully.

8️⃣ Create CloudFront Distribution

Origin Domain:
your-bucket-name.s3-website-region.amazonaws.com

Origin Protocol Policy: HTTP Only

Viewer Protocol Policy: Redirect HTTP to HTTPS

Minimum TLS Version: TLSv1.2

Wait for distribution status → Deployed

9️⃣ Verify HTTPS

Test:

http://your-cloudfront-domain

It should automatically redirect to:

https://your-cloudfront-domain

Check for 🔒 lock icon in browser.

🔐 Key Concepts Learned
✅ Static Website Hosting

Hosting static HTML/CSS files directly from S3.

✅ s3:GetObject Permission

Allows users to access objects inside the bucket.

✅ Bucket Policy

Defines who can access bucket resources.

✅ CloudFront CDN

Improves performance and enables HTTPS.

✅ HTTP → HTTPS Redirect

Ensures secure access to website.

✅ TLS (Transport Layer Security)

Encrypts communication between user and server.

📚 Commands Used
Git
git init
git add .
git commit -m "message"
git push
AWS CLI
aws s3 sync . s3://bucket-name
aws s3api put-bucket-policy --bucket bucket-name --policy file://policy.json
🌍 Final Output

The portfolio website is securely hosted using:

Amazon S3 (Static Hosting)

CloudFront (HTTPS & CDN)

🎯 Outcome

✔ Successfully deployed static website
✔ Configured public access correctly
✔ Enabled HTTPS using CloudFront
✔ Understood real-world cloud deployment workflow
