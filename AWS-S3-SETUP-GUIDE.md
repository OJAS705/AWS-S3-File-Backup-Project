# AWS S3 File Storage and Backup – Practical Guide

This is a beginner learning exercise. Keep the bucket private. S3 storage and requests may incur charges, so remove test files and the bucket when you finish.

## 1. Open AWS and select a region
1. Sign in to the AWS Management Console.
2. Select **Asia Pacific (Mumbai) – ap-south-1**.
3. Search for **S3** and open Amazon S3.

## 2. Create a bucket
1. Click **Create bucket**.
2. Enter a globally unique name, for example `ojas-kolhe-s3-backup-2027-12345`. If unavailable, add different numbers.
3. Keep the region as **Asia Pacific (Mumbai) ap-south-1**.
4. Keep **Block all public access** enabled.
5. Leave other settings at their defaults for this basic exercise.
6. Click **Create bucket**.

## 3. Enable bucket versioning
1. Open the bucket you created.
2. Select the **Properties** tab.
3. Find **Bucket Versioning** and click **Edit**.
4. Select **Enable**.
5. Click **Save changes**.

## 4. Create a sample file on your computer
1. Open Notepad.
2. Paste the following sample text:

   This is my AWS S3 file storage and backup practical.
   Student: Ojas Kolhe
   Batch: 2027

3. Save the file as `sample-backup.txt`.

Do not put private information in the sample file.

## 5. Upload the file
1. Return to your S3 bucket.
2. Open the **Objects** tab.
3. Click **Upload**.
4. Click **Add files** and select `sample-backup.txt`.
5. Click **Upload**.

## 6. Download the file
1. In the bucket's **Objects** tab, select `sample-backup.txt`.
2. Click **Download**.
3. Confirm the file downloads to your computer.

## 7. Test versioning
1. Open `sample-backup.txt` in Notepad and add a new line: `Version 2`.
2. Save the file.
3. Upload the updated file again using the same object name, `sample-backup.txt`.
4. Open the **Show versions** option in the Objects view (the wording may vary).
5. You should see more than one version of the object.

## 8. GitHub submission
1. Create a public GitHub repository named `AWS-S3-File-Backup-Project`.
2. Description: `AWS S3 File Storage and Backup`.
3. Upload the project files from this folder.
4. Commit the files.
5. To publish the project information page, open **Settings → Pages**.
6. Choose **Deploy from a branch**, branch **main**, folder **/(root)**, and save.
7. After deployment, GitHub displays a Pages URL. This Pages website is hosted by GitHub, not by AWS.

## 9. Clean up to avoid ongoing storage charges
1. In the S3 bucket, enable **Show versions** and delete all object versions and delete markers used in this exercise.
2. Delete any remaining objects.
3. Delete the bucket if you no longer need it.

## Viva terms
- **Amazon S3:** AWS object storage service.
- **Bucket:** A container for objects in S3.
- **Object:** A file and its metadata stored in a bucket.
- **Versioning:** Maintains multiple versions of an object.
- **Region:** The AWS geographic area where the bucket is created.
- **Private bucket:** A bucket whose objects are not publicly accessible by default.
