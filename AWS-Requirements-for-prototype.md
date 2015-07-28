## Settings
given the following settings in settings.py (in addition to those in settings-example.py)

wherever you see a bucket name apply a prefix to make it globally unique

    # SQS settings
    jr_sqs_region = 'eu-west-1'
    jr_S3_monitor_queue = 'xxawsxx-incoming-queue'

    # S3 settings
    jr_S3_monitor_bucket = 'xxawsxx-drop-bucket'
    jr_S3_EIF_bucket = 'botlite-naf-bucket'
    expanded_article_bucket = 'expanded-article-bucket'
    article_cdn_bucket ='article-cdn-bucket'
    # shouldn't need this but uploads seem to fail without. Should correspond with the s3 region
    # hostname list here http://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region
    s3_hostname = 's3-eu-west-1.amazonaws.com'
    workflow_context_path = 'workflow-context/'
    # REST endpoint for drupal node builder

    drupal_EIF_endpoint = 'http://127.0.0.1:5000/nodes'

If you are using an AWS account with access to an existing bot instance be sure to change the domain and create this as a domain in SWF

    # SWF queue settings
	domain = "not-Publish.dev"

## SQS

Create an SQS queue "xxawsxx-incoming-queue"

edit policy document:
(the number in the ARN might need to be different so copy it from the default policy shown in the console when you edit open the editor)

    {
      "Version": "2008-10-17",
      "Id": "example-ID",
      "Statement": [
        {
          "Sid": "",
          "Effect": "Allow",
          "Principal": {
            "AWS": "*" 
          },
          "Action": "SQS:SendMessage",
          "Resource": "arn:aws:sqs:eu-west-1:827129359416:xxawsxx-incoming-queue",
          "Condition": {
            "ArnLike": {
              "aws:SourceArn": "arn:aws:s3:*:*:xxawsxx-drop-bucket"
            }
          }
        }
      ] 
    }

create an SQS topic e.g. "workflow-starter-topic"
create another SQS queue e.g. "workflow-starter-queue"
create a policy for the queue to allow to topic to add messages

    {
      "Version": "2012-10-17",
      "Id": "arn:aws:sqs:eu-west-1:827129359416:workflow-starter-queue/SQSDefaultPolicy",
      "Statement": [
        {
          "Sid": "Sid1438095447029",
          "Effect": "Allow",
          "Principal": {
            "AWS": "*"
          },
          "Action": "SQS:SendMessage",
          "Resource": "arn:aws:sqs:eu-west-1:827129359416:workflow-starter-queue",
          "Condition": {
            "StringEquals": {
              "aws:SourceArn": "arn:aws:sns:eu-west-1:827129359416:workflow-starter-topic"
            }
          }
        }
      ]
    }
## S3

two buckets, example names:

- xxawsxx-drop-bucket
- botlite-naf-bucket
- expanded-article-bucket
- article-cdn-bucket

configure notifications for xxawsxx-drop-bucket:
- give an event name (e.g. 'AAA Event')
- Events ObjectCreated(All)
- Send To : SQS Queue 
- sqs queue: select "xxawsxx-incoming-queue"

## IAM User

### Managed Policies
- AmazonSQSFullAccess
- SimpleWorkflowFullAccess

### Inline Policy
(see explanation : https://docs.aws.amazon.com/AmazonS3/latest/dev/NotificationHowTo.html)

    {
        "Version": "2012-10-17",
        "Statement": [
            {
               
                "Effect": "Allow",
                "Action": [
                    "s3:*"
                ],
                "Resource": [
                    "arn:aws:s3:::xxawsxx-drop-bucket",
                    "arn:aws:s3:::xxawsxx-drop-bucket/*",
                    "arn:aws:s3:::botlite-naf-bucket",
                    "arn:aws:s3:::botlite-naf-bucket/*"
                ]
            }
        ]
    }

## SWF

Create a domain in SWF, e.g. "Publish.dev" or "not-Publish.dev" as specified in your settings.py above

register.py should create the required Workflow and Activity definitions. Checking in the console should include...

Workflow Types:
- NewS3File
- ProcessXMLArticle

Activity Types:
- ConvertJATS
- PostNAF
- ProcessNewS3File