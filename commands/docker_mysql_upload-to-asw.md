You can explicitly pass the bucket name via the `-b` (`--bucket`) option. This option forces the app to ignore `DOCKERIZER_AWS_S3_BUCKET_PREFIX`.


### Required environment variables ###

- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `DOCKERIZER_AWS_S3_REGION`: configured and provided by a responsible person
- `DOCKERIZER_AWS_S3_BUCKET_PREFIX` (optional): your team's or company convention. Is ignored when you explicitly pass bucket name via the `-b` (`--bucket`) option

For example, all our buckets are prefixed as `default-value-php-dept-`. Then client's tag goes, and bucket name becomes
something like `default-value-php-dept-acme`. This makes all bucket names unique, easy to identify and manage.
The person who creates a GitLab group can immediately create (or request creating) the AWS S3 bucket.






@TODO: add ability to explicitly pass ASW region instead of using the `DOCKERIZER_AWS_S3_REGION`. Right now, this is the only way region.



Command description must contain the following sections:
- Description
- Required arguments
- Required environment variables
- Examples

