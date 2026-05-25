
### S3 (simple Storage service)

• Global Object Storage Solution – Accessible globally but hosted regionally.

• Data is stored as objects (with metadata and a globally unique identifier).

• Public service with multi-connect access.

• Use cases include data lakes, websites, mobile apps,backups, archives, and big data analytics.

• Designed to offer 99.999999999 (11 9s) of durability.

• From a single CSV file to a high-resolution video.

### S3 Storage Classes

1. s3 Standard
2. s3 Standard-IA
3. S3 One-Zone IA
4. S3 Glacier- Instant Retrival
5. S3 Glacier- Flexible Retrival
6. S3 Glacier- Deep Archive
7. S3 Intelligent‑Tiering
8. S3 Express One Zone

#### Bucket Version

Note: once enable version we can disable it, but we can suspend it.
default version is disabled

### Performance Improvement of buckets docs
1. Modern S3 Prefix Design
- S3 now automatically scales request rates per prefix.
- Best Practice :- /logs/2026/05/11/app-id/file.json
   
2. Multipart upload
- Enable Multipart Upload
- For objects >100 MB (mandatory >5 GB)
- aws s3 cp bigfile.zip s3://my-bucket/ --multipart-chunksize-mb 64

### S3 bucket Life Cycle Management

S3 Lifecycle rules automatically transition or delete objects based on age, versions, 
or storage class—helping with cost optimization, compliance, and data hygiene.

S3 Standard → Standard‑IA → Intelligent‑Tiering → Glacier → Deep Archive

Automatically delete:
- Logs, Backups, Temp files, Old snapshots

### Best Practices (Enterprise‑Grade)
✅ Use prefix‑based rules

✅ Minimize overlapping rules

✅ Prefer Intelligent‑Tiering for uncertain patterns

✅ Always configure:
    Noncurrent version cleanup , Abort multipart uploads

✅ Review lifecycle via: S3 Storage Lens, AWS Cost Explorer

#### Common Mistakes to Avoid:

❌ No lifecycle on log buckets

❌ Versioning enabled without cleanup

❌ Glacier for frequently accessed data

❌ Lifecycle on buckets using Object Lock (restricted)

### Amazon S3 presingd url

A pre-signed URL (Presigned URL) in Amazon S3 is a temporary, time-limited URL that lets someone upload (PUT)
 or download (GET) an S3 object without needing AWS credentials—because the URL already contains a signature
 generated using your IAM permissions.

- Allow users to download a private object for a limited time
- Allow users to upload directly to S3 (best for web/mobile apps) without routing large files through your server
- Share a private file securely (valid for minutes/hours)

### Amazon s3 Object Lock

S3 Object Lock is a feature that helps you prevent objects from being deleted or modified for a fixed period 
or indefinitely—this is called WORM (Write Once Read Many).

- Regulatory compliance (finance, healthcare, audit logs)
- Ransomware protection (prevents deletion/overwrite)

### Amazon S3 Select and Glacier 

S3 Select allows you to retrieve only a subset of data from an object using SQL queries, instead of downloading the whole file.

Query S3 objects using SQL expressions
it works with CSV,JSON,Parquet files


