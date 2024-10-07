
## Setting Up Your AWS S3 Bucket Using AWS Learner Lab
### 1. Login to AWS Learner Lab
* Access your AWS Learner Lab (provided by your organization/institution).
* Launch the AWS Console from the Learner Lab dashboard.
### 2. Navigate to S3
* In the AWS Console, use the search bar to look for S3 and click on the service to access the S3 dashboard.
### Screenshot: AWS S3 Dashboard

![AWS console with S3 selected](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204115.png)

### 3. Create a New S3 Bucket
* Click Create bucket.
1. Set a unique bucket name (e.g., your-site-name).
* Select the AWS region closest to your users (default may be selected by the Learner Lab).
* Uncheck Block all public access.
* Confirm the security warning by checking the acknowledgment box.
* Click Create Bucket.
### Screenshot: Create New Bucket Form

![screenshot here showing the form where users set the bucket name, region, and public access settings.](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204453.png)
### 4. Upload Website Files
* Click on your bucket name from the list.
* Go to the Upload tab.
* Click Add files and select all your website files (e.g., index.html, styles.css, app.js).
* Click Upload.
### Screenshot: Bucket Upload Section

![screenshot here showing the "Upload" section of your bucket where the files are added.](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204519.png)

### 5. Enable Static Website Hosting
* Go to the Properties tab.
* Scroll down to Static website hosting.
* Select Use this bucket to host a website.
* Set the index document to index.html (you can also specify error.html for error pages).
* Save the changes.
 ### Screenshot: Enable Static Website Hosting

![screenshot here showing the static website hosting settings and how to specify index.html.](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204558.png)

### 6. Make Your Files Public
* Go to the Permissions tab.

* Scroll to Bucket Policy and click Edit.

* Add the following policy to allow public access to your files:

json

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::your-bucket-name/*"
        }
    ]
}
* Replace your-bucket-name with your actual bucket name.

* Click Save to apply the policy.

### Screenshot: Bucket Policy Configuration 

![screenshot here showing where the bucket policy is added and the public access is set.](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204633.png)

### 7. Test Your Website
* Once static hosting is enabled, AWS will provide a website endpoint URL in this format: http://your-bucket-name.s3-website-region.amazonaws.com
* Open the URL in your browser to verify that your website is running successfully.
### Screenshot: S3 Website Endpoint URL

![screenshot here showing the website URL and how to access it.](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204722.png)

![Final website](https://github.com/Hash2402/WebProject-Part3/blob/master/wiki/Screenshot%202024-10-06%20204733.png)
