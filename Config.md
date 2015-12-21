### Config Properties

The following are configuration parameters that will have to be changed for your project (mostly AWS), inside of the `config.json` file:

#### General

* `mode` - `dev` for local development or `prod` for production.

#### Mongodb

* `salt` - used in mongo to encrypt certain data that is more sensitive. 
* `mongo_path_dev` - location of your database for local development.
* `mongo_path_prod` - location of your database for production.

#### AWS

* `aws_account_id` - your AWS account id, that can be copied from your AWS console.
* `aws_access_key_id` - access key id that can be copied from your AWC console - IAM user information.
* `aws_secret_access_key` - access secret that can be copied from your AWC console - IAM user information.
* `aws_bucket` - the bucket in S3 that is used for all images.
* `aws_region` - the location of your virtual servers.
* `aws_logging` - allows AWS to log your console (mostly set to false).
* `aws_s3_domain` - the path to the S3 bucket domain that will be combined with the direct path to an asset.

> You can also include `.thanos.config` in your main user directory to overwrite the default `config.json`; this is used mostly for local development.