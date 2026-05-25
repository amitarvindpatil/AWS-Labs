
## AWS Storage Comparison: EBS vs EFS vs S3

| Feature        | EBS                     | EFS                        | S3                     |
|----------------|--------------------------|-----------------------------|-------------------------|
| Storage Type   | Block                    | File                        | Object                  |
| Attach To      | Single EC2               | Multiple EC2                | Access via API          |
| Performance    | High (low latency)       | Medium                      | Depends on network      |
| Scalability    | Manual resize            | Auto scales                 | Unlimited               |
| Access Mode    | OS-level disk            | Shared filesystem (NFS)     | HTTP/HTTPS              |
| AZ Scope       | Single AZ                | Multi-AZ                    | Region-wide             |
| Mountable      | Yes                      | Yes                         | No                      |
| Best For       | Databases, OS            | Shared apps                 | Backup, static content  |
