# AWS S3 Static Website Hosting

A beginner-friendly project that demonstrates how to host a static personal portfolio website using Amazon S3.

## Project overview
This project contains a responsive HTML/CSS portfolio website and instructions for hosting it as a static website on Amazon S3.

## Technologies
- Amazon S3
- AWS IAM
- HTML5
- CSS3

## Files
- `website/index.html` — portfolio homepage
- `website/style.css` — page styling

## Deploy on Amazon S3
1. Sign in to the AWS Management Console.
2. Open **Amazon S3** and create a bucket with a globally unique name.
3. Open the bucket's **Properties** tab.
4. Under **Static website hosting**, choose **Edit**, enable hosting, and set `index.html` as the index document.
5. Upload the contents of the `website` folder (`index.html` and `style.css`) to the bucket.
6. Configure access only as required for your learning environment. If using a public website, review AWS's S3 Block Public Access and bucket-policy guidance carefully; never expose private files.
7. Open the **Bucket website endpoint** shown in the Static website hosting section.

## Security and cost notes
- Use a dedicated learning bucket and do not upload personal or confidential information.
- Do not publish AWS access keys or passwords.
- S3 charges may apply. Review the AWS Free Tier and pricing, set a billing alert, and delete the test bucket when finished.
- For production hosting, consider CloudFront and HTTPS.

## Learning outcomes
- Created and configured an S3 bucket.
- Uploaded static website files.
- Learned the basics of static website hosting and IAM/access permissions.

## Important
This repository provides the starter files and deployment guide. Add your own screenshots and the live website URL after you complete the AWS deployment. Do not describe the project as deployed until you have tested it.
