High-Availability Static Web Deployment (S3 & CloudFront)

**Author:** Daniel Akinrinmade
**Date:** February 15 2026
**Architecture:** Serverless (S3 Orgin + CloudFront Edge)
**Tools:** AWS CLI, AWS Management Console, Git

## 1. Executive Summary 
**The Objective:**
To deploy a scalable,globally available static website for the Cloud Computing project. The goal was to transition from local development to a production-grade cloud environment usind AWS managed services.

**The Solution :**
I designed a serverless architecture using **Amazon S3** for durable object storage and **Amazon CloudFront** as a content Delivery Network (CDN).

A. **S3 (Simple Storage Service):** Acts as the "Origin, " hoating the raw HTML, CSS, and JS files.
B. **CloudFront:** Caches content at Edge Location worldwide, ensuring low latency and high transfer speeeds for users regardless of their physical location

## 2. Architecture Diagram
![AWS-Static-Website-Architecture-White](images/AWS-Static-Website-Architecture-White.png)

**Traffic Flow:**
1. **User** requests the website via the CloudFront Domain URL.
2. **CloudFront** checks the cloest Edge Location for cached content.
3. If not cached (Cache Miss), CloudFront forwards the request to the **S3 Bucket**.
4. **S3** returns the content to CloudFront, which caches it and saves it to the user 

## 3. Implementation Steps
To demostrate infrastructure proficiency (because i've been learning myself outside class), I utilized the **AWS Command Line Interface (CLI)** for the storage configuration, ensuring reproducibility and speed.

### Phase 1: Storage Configuration (S3)

**Step 1: Bucket Creation & Public Acess**
I created a unique bucket and explicitly configured public access settings to allow global reachability for the static images.

# Create the bucket in US East (N. Virginia)
	aws s3 mb s3://daniel-capstone-project-2026 --region us-east-1 

or (that's if you did the step 2 first which should have been the process)
	aws s3 mb s3://$BUCKET_NAME --region $REGION

# Disable "Block Public Access" to allow public policy application
	aws s3api put-public-access-block \
	--bucket daniel-capstone-project-2026 \
	--public-access-block-configuration "BlockPublicAcls=false",IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"

or (that's if you did the step 2 first which should have been the process)
	aws s3api put-public-access-block \
	--bucket $BUCKET_NAME \
	--public-access-block-configuration "BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false"

![S3-creation-Dashboard-snapshot](images/S3-creation-Dashboard-snapshot.png)

![S3-allow-public-access-Dashboard-with-CLI-snapshot](images/S3-allow-public-access-Dashboard-with-CLI-snapshot.png)

**Step 2 : Environment Setup**
I started by defining variables this ensures consistency across all commands.
	export BUCKET_NAME=daniel-capstone-project-2026

	export REGION=us-east-1

![variable-defination](images/variable-defination.png)

**Step 3: Security Policy (Bucket Policy)**
I applied a JSON-based resource policy to grant s3:GetOject permissions to the public ("*").
# Generate and apply policy dynamically

cat <<EOF >bucket_policy.json 
	{
		"Version": "2012-10-17",
		"Statement": [
			{
				"Sid": "PublicReadGetObject",
				"Effect": "Allow",
				"Principal": "*",
				"Action": "s3:GetObject",
				"Resource": "arn:aws:s3:::$BUCKET_NAME/*"
			}
		]
	}
	EOF

	aws s3api put-bucket-policy --bucket $BUCKET_NAME --policy file://bucket_policy.json

![Security-Policy-Creation-and-Application](images/Security-Policy-Creation-and-Application-Dashboard.png)

![Security-Policy-Creation-and-Application](images/Security-Policy-Creation-and-Application-Dashboard.png)


**Step 5: Configure Static Website Hosting**
This tells S3 to treat my bucket like a website.

	aws s3 website s3://$BUCKET_NAME --index-document index.html --error-document index.html

**Step 6: Sync Files ("Deployment")**
Instead of manual uploads, i synchronized my local development environment with the s3 orgin.
	aws s3 sync . s3://$BUCKET_NAME 

![Dashboard-before-Sync-Files](images/Dashboard-before-Sync-Files.png)
![Dashboard-after-Sync-Files](images/Dashboard-after-Sync-Files.png)

### Phase 2: Global Content Delivery (Amazon CloudFront)
**The Objective:**
Enhance the website's performance and security by deploying a Content Delivery Network(CDN) to cache images at AWS Edge locations globally

## 1. Distribution Deployment
I create a CloudFront distribution pointing to the s3 bucket as the origin. This configuration ensures that user requests are routed to the nearest Edge Location, significantly reducing latency commpared to direct s3 access.
	aws cloudfront create-distribution \ 
	--origin-domain-name $BUCKET_NAME.s3.amazonaws.com \
	--default-root-object index.html

## 2. Verification
Upon successful deployment, CloudFront assigned a unique domain name (e.g E2N26U32A3AIIL.cloudfront.net ). I verified the deployment by accessing this domain in a web browser and confirming that the "Created by Daniel" header was visible and the CSS styles rendered correctly.

**S3 Origin URL**: http://daniel-capstone-project-2026-v1.s3-website-us-east-1.amazonaws.com

**CloudFront CDN USL**: https://dgj2c9sscpl8.cloudfront.net

### Phase 3: Version Control (Git & Github)
To ensure the project was properly documented and backed up, i utilized Git for Version control

**Step 1: initialization & Staging**
I initialized the repository and organized the required screenshot into the images/ directory

	git init
	git branch -M main
	git add .

**Step 2: Commit & Push**
I commited the codebase with a descriptive message and pushed it to the remote Github repository 

## Commit
	git commit -m "Initial submission: S3 and CloudFront Capstone Project"

**Step 3 Push code to Github**
	git remote add origin https://github.com/akinrinmade/daniel-aws-static-web-capstone.git

## 5.Verification & Evidence
The following evidence captures the successful deployment as required by the project specification.

**S3 Configuration**: Screenshot showing Static Website Hosting enabled.
![s3-arn-deployed](images/s3-arn-deployed.png)

**S3 Uploads**: Screenshot showing the file list in the bucket.
![s3-upload-success](images/s3-upload-success.png)

**Live Site**: Screenshot of the browser loading the CloudFront URL.
![cloudfront-dns](images/cloudfront-dns.png)

## 6. Challenges & Troubleshooting
**Issue**: Command line typo
**Root Cause** : Human error
**Fix**: I learned to go over my command again and again

## 7. Key Learnings
**IaC over Console**:Using the CLI is significantly faster and less errot-prone than clicking through the AWS Mangement Console.
**CDN Performance**: I observed that accessing the S3 object URL directly was functional, but the CloudFront URL provided HTTPS security without extra configuration

## 9. Cleanup (Cost Management)
To adhere to cloud cost-optimization best practices and prevent unnessary billing for idle resources, i executed a strict teardown protocol immediately after project validation.

**Step 1**: Resource Identification
I queried the AWS CLI to retrive the specific distribution ID and S3 Bucket name required for deletion, ensuring no other resources were accidentally targeted.

# Identify CloudFront ID
	aws cloudfront list-distributions --query "DistributionList.Items[*].{ID:Id, Status:Status, Domain:DomainName}" --output table

# Identify S3 Bucket
aws s3 ls

![Resource-Identification](images/Resource-Identification.png)

**Step 2**: Disable CloudFront Distributions
Since live distribution cannot be deleted, i programmatically disabled them. For each identified ID,i retrived the configuration ETag and updated the status to Disabled.
# Export the ID variable (Repeated for each Distribution ID)
	export DIST_ID=E3C0R56KATXGW  # Example ID 1
# export DIST_ID=E2N26U32A3AIIL  # Example ID 2 (Redundant instance)

# Fetch current ETag
	export ETAG=$(aws cloudfront get-distribution --id $DIST_ID --query "ETag" --output text)

# Disable the distribution using jq to modify the config JSON on the fly
	aws cloudfront update-distribution \
	    --id $DIST_ID \
	    --if-match $ETAG \
	    --distribution-config "$(aws cloudfront get-distribution-config --id $DIST_ID --query DistributionConfig | jq '.Enabled = false')"

# Delete the first and second 
	export DIST_ID=E3C0R56KATXGW
	
	export ETAG=$(aws cloudfront get-distribution --id $DIST_ID --query "ETag" --output text)

	aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG

	export DIST_ID=E2N26U32A3AIIL

	export ETAG=$(aws cloudfront get-distribution --id $DIST_ID --query "ETag" --output text)

	aws cloudfront delete-distribution --id $DIST_ID --if-match $ETAG

# Delete the Capstone Bucket
aws s3 rb s3://daniel-capstone-project-2026 --force