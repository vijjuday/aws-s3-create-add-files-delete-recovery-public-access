# jijju.txt traveled from Mumbai to Virginia.

No team. Just my console and 18 screenshots as proof.

Buckets:
- jijjuday-s3-bucket [ap-south-1]
- jijjuday-s3-bucket-replica [us-east-1]
Role: s3crr_role_for_jijjuday-s3-bucket

---
### How it happened - 18 frames:

**START:**
- s3 Bucket created in Mumbai

**UPLOAD:**
- 1st file upload - jijju.txt
- 2nd file upload - version 2
- Both versions live

**DELETE & LEARN:**
- Delete object
- Deleted file disappears when versioning is hidden
- Show versions ON -> Delete marker visible
- After delete marker -> History is still there

**REPLICATION:**
- Created replica bucket in Virginia
- Configured replication rule - Mumbai -> Virginia

**MAKE IT REAL:**
- Set object public access
- Changed storage class to STANDARD_IA
- Set bucket policy
- Copied object URL

**SUCCESS:**
- Pasted in browser - jijju.txt opened.
- That's it. My name is on the internet now.

Link: https://jijjuday-s3-bucket.s3.ap-south-1.amazonaws.com/jijju.txt

---
### Folder:
S3 FULL PROJECT screenshots / screenshots
18 .png files. No AI. Just console.

This is a s3 project for knoledgemnt

- Uday