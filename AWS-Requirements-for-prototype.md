## S3

two buckets, example names:

xxawsxx-drop-bucket
botlite-naf-bucket

## IAM User

### Managed Policies
AmazonSQSFullAccess
SimpleWorkflowFullAccess

### Inline Policy

`{`
    `"Version": "2012-10-17",`
        `"Statement": [`
            `{`
                `"Sid": "Stmt1430698633000",`
                `"Effect": "Allow",`
                `"Action": [`
                    `"s3:*"`
                `],`
                `"Resource": [`
                    `"arn:aws:s3:::xxawsxx-drop-bucket",`
                    `"arn:aws:s3:::xxawsxx-drop-bucket/*",`
                    `"arn:aws:s3:::botlite-naf-bucket",`
                    `"arn:aws:s3:::botlite-naf-bucket/*"`
                `]`
            `}`
        `]`
    `}`