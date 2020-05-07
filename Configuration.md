Repository configuration is a yaml file located at configuration directory root. Repository name will be the same as configuration file name. Valid repository name must be at least 3 characters length and less than 33, may contain lower Latin characters, digits and underscores: `[a-z0-9_]{3,32}`:
 - `my_rpm_repo1` - valid
 - `2maven` - valid
 - `my-repo` - invalid
 - `MyRepo` - invalid

## Repository configuration

Repository configuration consists in two parts (some parts are optional):
 - `type` (required) - repository type name
 - `storage` (required) - repository storage configuration, may be different for some storages
 - `permissions` (optional) - permission settings, repository considered to be public if `permissions` is ommited

Example:
```yaml
repo:
  type: maven
  storage:
    type: fs
    path: /var/artipie/maven
  permissions:
    user_name:
      - download
      - deploy  
```

### Repository type

Possible names are: `maven`, `file`, `rpm`, `nuget`, `npm`, `docker`, `go`, `php`, `npm-proxy`

### Storage settings

Must have `type` field which determinate storage type, can be `fs` for file system or `s3` for S3 blob storage API.

File system storage should contain the location of storage root in the local file system:
```yaml
storage:
  type: fs
  path: /var/artipie
```

S3 storage configuration contains these parameters:
 - `bucket` (required) - S3 bucket name
 - `region` (optional) - AWS region name
 - `url` (optional) - S3 URL
 - `endpoint` (optional) - S3 endpoint, can be used for non-AWS S3 API
 - `credentials` (required) - S3 credentials
   - `type` (required) - credentials type (can be `basic` for now)
   - `accessKeyId` - AWS API access key for user with S3 bucket read and write permissions
   - `secretAccessKey` - AWS API secret key for access key

Example
```yaml
storage:
  type: s3
  region: eu-central-1
  url: s3://artipie.test/binary
  endpoint: https://s3.eu-central-1.amazonaws.com
  bucket: artipie.test
  credentials:
    type: basic
    accessKeyId: <access-key>
    secretAccessKey: <secret-key>
```

### Permissions

TBD..


