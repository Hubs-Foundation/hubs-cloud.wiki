Rough sketch of how to create and submit a new Hubs Cloud template/AMI:

- If necessary, build the new AMIs
  - A new AMI is necessary if anything has changed with the boot scripts, or we want/need to burn in a new base version of a habitat package if it turns out there are remaining bugs with bootstrapping the existing burned in ones.
  - Packer build is in secrets repo `packer/polycosm` - run `packer build image.aws.json` to build AWS AMI. run `build-beta.sh` to build AMI bound to unstable channels.
    - Install `packer` from: https://learn.hashicorp.com/tutorials/packer/getting-started-install
  - After AMIs are built, the AWS `manifest` file in the repo will be modified to have references to the new AMIs. Check these in, they are needed by the template publication script below.
  - If there are new AMIs they must be scanned + shared with AWS Marketplace via this tool: https://aws.amazon.com/marketplace/management/manage-products/?#/manage-amis.unshared
    - At the time of this writing, the packer build script was recently updated to make AMIs non-public. (see commit 63111009037287ff9fec in the secrets repo.) However, a new AMI has not been submitted since this change - it is unlikely that the AMI needs to be public for it to be scanned by amazon, but if so, you'll need to revert the commit and make a public AMI available for scanning. 
  - Note that because of SSH 2FA being built-in, our AMIs will fail scanning, since the scanner won't be able to connect. This is OK, we have been approved regardless now that our project has gone through extensive review. I guess this means we're one of the few, if any, AMIs that have 2FA on SSH set up out of the box!
- Publish the new templates to S3 via `publish.sh` in `hubs-ops/cloudformation`. The publish script will look in the manifest file in your secrets repo checkout for the AMI ids to inject into the template.
  - At this point, you can test the new stack by just running Cloudformation and pointing to the yml files in our bucket. The AMIs will only work in our account, so you'll need to create stacks there.
- Log on to the AWS Seller Console via your `mozilla-aws-marketplace` AWS account: https://aws.amazon.com/marketplace/management/signin
  - If you don't have access you'll need someone to add an IAM account for you in `mozilla-aws-marketplace` and also grant you access to the seller console. https://docs.aws.amazon.com/marketplace/latest/userguide/detailed-management-portal-permissions.html
  - This console has bugs. You may need to do it in a private tab if you get blank pages.
- Go to "Assets" -> "File Upload"
- Download the last submitted "Product Load Form" at the bottom. It's an absurdly wide Excel spreadsheet.
- Update and upload the new "Product Load Form". Try to follow the convention of adding a version number. The template URLs won't need to change. Any copy, pricing, or new AMI needs to be updated accordingly. This includes a new version number for the offering and info about what has changed.
- Once uploaded, you'll probably need to ping our internal AWS contact to let them know we would like to make an update. 