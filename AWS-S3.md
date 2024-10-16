* [YT Tutorial S3 with Spring](https://www.youtube.com/watch?v=vY7c7k8xmKE&ab_channel=JavaTechie)
* [YT - Spring S3  ](https://www.youtube.com/watch?v=jxKEBz_4ukI&ab_channel=CypcodeStudios)

### Add permissions 
```json
{
    "Version": "2012-10-17",
    "Id": "Policy",
    "Statement": [
        {
            "Sid": "statement",
            "Effect": "Allow",
            "Principal": {
                "AWS": "{{copy ARN from your USER that you put Credentials to AWS S3 Access ENVs}}"
            },
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::{{Yout bucekt name}}/*",
                "arn:aws:s3:::{{Yout bucekt name}}"
            ]
        }
    ]
}
```