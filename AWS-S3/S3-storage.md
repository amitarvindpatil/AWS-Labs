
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

### Performance Improvement of buckets docs
1. Modern S3 Prefix Design
- S3 now automatically scales request rates per prefix.
- Best Practice :- /logs/2026/05/11/app-id/file.json
   
2. Multipart upload
- Enable Multipart Upload
- For objects >100 MB (mandatory >5 GB)
- aws s3 cp bigfile.zip s3://my-bucket/ --multipart-chunksize-mb 64

