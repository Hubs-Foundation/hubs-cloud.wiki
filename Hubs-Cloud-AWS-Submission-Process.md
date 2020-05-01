Rough sketch of how to submit a new Hubs Cloud template:

- If necessary, build the new AMIs
  - If there are new AMIs they must be scanned + shared with AWS via this tool: https://aws.amazon.com/marketplace/management/manage-products/?#/manage-amis.unshared
  - Note that because of 2FA, our AMIs will fail scanning. This is OK, we have been approved regardless now that our project has gone through extensive review.
- Publish the new templates to S3 via `publish.sh` in `hubs-ops/cloudformation`
- Log on to the AWS Seller Console via your `mozilla-aws-marketplace` AWS account: https://aws.amazon.com/marketplace/management/signin
  - This console has bugs. You may need to do it in a private tab if you get blank pages.
- Go to "Assets" -> "File Upload"
- Download the last submitted "Product Load Form" at the bottom. It's an absurdly wide Excel spreadsheet.
- Update and upload the new "Product Load Form". Try to follow the convention of adding a version number. The template URLs won't need to change. Any copy, pricing, or new AMI needs to be updated accordingly. This includes a new version number for the offering and info about what has changed.
- Once uploaded, you'll probably need to ping our internal AWS contact to let them know we would like to make an update. 