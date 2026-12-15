# Optional Config - Fusion Binary Vendoring
Wave-Lite allows you to augment your container manifests in flight. For example, pre-existing containers requiring Seqera's Fusion binary will undergo the following process:

1. Container manifest is retrieved from the source registry by Wave-Lite.
2. Wave-Lite adds an additional manifest layer which points to a storage location where the Fusion binary can be found.
3. The augmented manifest is returned to the compute node for blob retrieval and container creation.

By default, the injected Fusion storage location points to a Seqera-managed Content Delivery Network (CDN): `https://fusionfs.seqera.io/`.


## How Seqera Publishes The Fusion Binary on `http://fusionfs.seqera.io`
Seqera publishes each Fusion release as a binary archive plus a JSON configuration file. The `location` field in the JSON file points to the archive.

Seqera publishes two kinds of JSON file:

- **Pinned** — one file per release, named for the full Major-Minor-Patch version. For example, `https://fusionfs.seqera.io/releases/v2.5.0-amd64.json` always points to Fusion v2.5.0.
- **Floating** — one file per Major-Minor branch. Seqera updates this file to point to the latest patch release in that branch. For example, `https://fusionfs.seqera.io/releases/v2.5-amd64.json` might point to Fusion v2.5.16.

By default, Nextflow uses a floating JSON file. Your pipelines stay on one Major-Minor branch and get new patch releases automatically, without changes to pipeline configuration.

#### Example
```bash
$ curl -fsSL -o v2.5.0-amd64.json https://fusionfs.seqera.io/releases/v2.5.0-amd64.json && cat v2.5.0-amd64.json
  {
    "entrypoint": [ "/usr/bin/fusion" ],
    "env": [ "FUSION_CONFIG_PROFILE=nextflow", "FUSION_COMPACT_SYMLINKS=true", "FUSION_SHOW_GLOBAL_INFO=true" ],
    "layers": [
      {
        "location": "https://fusionfs.seqera.io/releases/pkg/2/5/0/fusion-amd64.tar.gz",
        "gzipDigest": "sha256:47d8862d0a27838a888a65265c081a21eb30052e2914baeaed5ea301a04a6b85",
        "gzipSize": 36067881,
        "tarDigest": "sha256:c4ac9c2aa25febb441f1a0e5161eaeb774f9c1a3f52c1a6564694f17fd978acc",
        "skipHashing": true
      }
    ]
  }

# Current as of when this example was written, latest Fusion patch version is v2.5.16.
$ curl -fsSL -o v2.5-amd64.json https://fusionfs.seqera.io/releases/v2.5-amd64.json && cat v2.5-amd64.json
  {
    "entrypoint": [ "/usr/bin/fusion" ],
    "env": [ "FUSION_CONFIG_PROFILE=nextflow", "FUSION_COMPACT_SYMLINKS=true", "FUSION_SHOW_GLOBAL_INFO=true", "FUSION_TRACER_ENABLED=true" ],
    "layers": [
      {
        "location": "https://fusionfs.seqera.io/releases/pkg/2/5/16/fusion-amd64.tar.gz",
        "gzipDigest": "sha256:c447258d3b5887cc30a3ba7679ad5a171d90443c072e92961fa2308328a396ee",
        "gzipSize": 59902986,
        "tarDigest": "sha256:acffa9e488165072082ceb26287a85a0b7f2c6314d44efd39704078f1ce9406e",
        "skipHashing": true
      }
    ]
  }
```


## Consideration - To Vendor or Not to Vendor?
The default implemenation offers pros and cons:

#### Pros
- You externalize hosting & distribution responsibilities to Seqera.
- You avoid additional pipeline configuration requirements within your Seqera Platform instance.
- You (potentially) avoid extra object storage permissions granted to your compute nodes.
- You do not need to follow upstream Seqera development work as closely (_i.e. Fusion patch releases_).

#### Cons
- You retain an external dependency to a Seqera-managed asset.
- An additional egress route must be whitelisted.
- You must monitor the upstream Seqera release channel and develop a process to bring new Fusion versions in-house.

Many Fusion clients choose to stay with the default implementation. Others choose to follow the vendoring path for compliance purposes.


## Vendoring Steps
The following steps provide guidance on how to vendor your own Fusion binary instance. **Please note:**

1. These steps assume you will store the binary in an S3 bucket (_other options are possible but will not be covered_).
1. These steps will focus on vendor exact major-minor-patch versions, with an optional step for creating a sliding patch tracker.
1. Steps use Fusion `v2.5.0` as an example. Update with your desired version(s), as required.
1. Both Fusion files must be made available for unauthenticated download.


### Prerequisites

- AWS CLI configured with appropriate permissions
- Access to the target S3 bucket
- `curl` or `wget` installed


### Target Outcome (S3 Storage Example)
Your S3 bucket will follow this structure (_content dependent on Fusion versions downloaded_):

```
your-bucket/
├── fusion/
│   ├── v2.5.0-amd64.json
│   ├── v2.5.16-amd64.json
│   ├── v2.5-amd64.json          # Optional floating file (copy of v2.5.16-amd64.json)
│   └── pkg/
│       └── 2/
│           └── 5/
│               ├── 0/
│               │   └── fusion-amd64.tar.gz
│               └── 16/
│                   └── fusion-amd64.tar.gz
```


### Steps

#### 1. Download Required Files

Download both the configuration JSON and the container archive:

1. Use a JSON pinned to an exact Fusion version (`vX.Y.Z-amd64.json`), and
2. Download the archive from the `location` field in that JSON.

```bash
# 1) Download the config file pinned to Fusion 2.5.0
curl -fsSL -o v2.5.0-amd64.json https://fusionfs.seqera.io/releases/v2.5.0-amd64.json

# Download the container archive the JSON's `location` points to
curl -fsSL -o fusion-amd64.tar.gz https://fusionfs.seqera.io/releases/pkg/2/5/0/fusion-amd64.tar.gz
```

#### 2. Update Configuration

Modify the `v2.5.0-amd64.json` file to point to your S3 bucket. Replace the `location` field with your S3 URL:

```jsonc
// WARNING: Hashes are example only.
{
  "entrypoint": ["/usr/bin/fusion"],
  "env": [
    "FUSION_CONFIG_PROFILE=nextflow",
    "FUSION_COMPACT_SYMLINKS=true",
    "FUSION_SHOW_GLOBAL_INFO=true",
    "FUSION_TRACER_ENABLED=true"
  ],
  "layers": [
    {
      "location": "https://<YOUR-BUCKET>.s3.<YOUR_REGION>.amazonaws.com/fusion/pkg/2/5/0/fusion-amd64.tar.gz",
      "gzipDigest": "sha256:47d8862d0a27838a888a65265c081a21eb30052e2914baeaed5ea301a04a6b85",
      "gzipSize": 36067881,
      "tarDigest": "sha256:c4ac9c2aa25febb441f1a0e5161eaeb774f9c1a3f52c1a6564694f17fd978acc",
      "skipHashing": true
    }
  ]
}
```

#### 3. Upload Files to S3

Upload both files to your private S3 bucket:

```bash
# Upload the config file & container archive
aws s3 cp v2.5.0-amd64.json s3://your-bucket/fusion/v2.5.0-amd64.json
aws s3 cp fusion-amd64.tar.gz s3://your-bucket/fusion/pkg/2/5/0/fusion-amd64.tar.gz
```

#### 4. Add S3 Bucket Policy
Assuming you are not using a public-by-default S3 Bucket, you must make the Fusion assets public with a Bucket Policy similar to:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadForSpecificFile",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": [
                "arn:aws:s3:::<YOUR_BUCKET>/fusion/pkg/2/5/0/fusion-amd64.tar.gz",
                "arn:aws:s3:::<YOUR_BUCKET>/fusion/v2.5.0-amd64.json"
            ]
        }
    ]
}
```

You may wish to add [access restrictions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/example-bucket-policies.html#example-bucket-policies-folders) to tighten the Bucket Policy. For example, this policy grants access only to explicitly tagged files (_AWS tag `public=true`_):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadForSpecificFile",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": [
                "arn:aws:s3:::<YOUR_BUCKET>/fusion/pkg/2/5/0/fusion-amd64.tar.gz",
                "arn:aws:s3:::<YOUR_BUCKET>/fusion/v2.5.0-amd64.json"
            ]
        },
        {
            "Sid": "DenyNonPublicObjectsOrUnauthorizedRoles",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::<YOUR_BUCKET>/*",
            "Condition": {
                "StringNotEquals": {
                    "s3:ExistingObjectTag/public": "true"
                }
            }
        }
    ]
}
```

#### 5. Optional: Add a Floating JSON File
A floating JSON file lets your pipelines pick up new patch releases without a change to Nextflow configuration. You own the updates: each time you vendor a new patch release, you replace the floating file.

The floating file is a copy of the pinned JSON file for the latest patch release that you vendored. Copy the whole file, not only the `location` field. The digests and sizes must match the archive, and the `env` list can change between patch releases (for example, v2.5.16 adds `FUSION_TRACER_ENABLED=true`).

1. Copy the pinned JSON file to the floating file name:

    ```bash
    aws s3 cp s3://your-bucket/fusion/v2.5.0-amd64.json s3://your-bucket/fusion/v2.5-amd64.json
    ```

2. Add the floating file to the `Resource` list in the bucket policy from step 4:

    ```json
    "arn:aws:s3:::<YOUR_BUCKET>/fusion/v2.5-amd64.json"
    ```

3. When you vendor a later patch release, do steps 1-4 for that release. Then overwrite the floating file with the new pinned JSON file:

    ```bash
    aws s3 cp s3://your-bucket/fusion/v2.5.16-amd64.json s3://your-bucket/fusion/v2.5-amd64.json
    ```

Keep the older pinned files and archives in the bucket. Pipelines that use a pinned URL continue to work, and you can roll back by copying an older pinned file over the floating file.


## Nextflow Configuration
To use the vendored Fusion version, Nextflow to tell it to use your vendored versions rather than the `fusionfs` default.

Set `fusion.containerConfigUrl` to the URL of your pinned or floating JSON file:

```groovy
// Pinned: always uses Fusion v2.5.0
fusion.containerConfigUrl = 'https://<YOUR-BUCKET>.s3.<YOUR_REGION>.amazonaws.com/fusion/v2.5.0-amd64.json'

// Floating (optional step 5): uses the latest v2.5 patch release that you vendored
fusion.containerConfigUrl = 'https://<YOUR-BUCKET>.s3.<YOUR_REGION>.amazonaws.com/fusion/v2.5-amd64.json'
```

You can pass this value to Nextflow in four ways. If you set the value in more than one place, the option with the highest precedence wins. The following options are in order from highest to lowest precedence.

#### Option 1: Launch Form
In the pipeline launch form, add the setting to the **Nextflow config file** field. To keep the setting for later runs, add it to the pipeline definition in the Launchpad. Use this option to set the URL for one pipeline.

#### Option 2: Compute Environment Global Config
In the compute environment, add the setting to the **Global Nextflow config** field. The setting applies to every pipeline run that uses the compute environment. Seqera Platform prefills this value into the launch form, and a value in the launch form overrides it.

**Note:** Clearing the value in the launch form doesn't remove it. The global config still applies.

#### Option 3: Pipeline Repository
Add the setting to the `nextflow.config` file in the pipeline repository. Use this option when you own the pipeline code, or when you run Nextflow from the command line.

#### Option 4: Environment Variable
Nextflow reads the `FUSION_CONTAINER_CONFIG_URL` environment variable only if no configuration sets `fusion.containerConfigUrl`. In the compute environment, add an environment variable with these values:

- **Name:** `FUSION_CONTAINER_CONFIG_URL`
- **Value:** the URL of your pinned or floating JSON file
- **Target:** **Head job**. The Nextflow head job reads the variable, not the compute jobs.

**Caution:** You can't edit compute environment variables after you create the compute environment. To change the URL, you must create a new compute environment. A floating JSON file lets you pick up new patch releases without changing the URL.

For command-line runs, export the variable before you run Nextflow:

```bash
export FUSION_CONTAINER_CONFIG_URL='https://<YOUR-BUCKET>.s3.<YOUR_REGION>.amazonaws.com/fusion/v2.5-amd64.json'
```


## Caveat: Seqera Platform <= v26.2.5
**Warning:** A later Seqera Platform release adds a compatibility catalog. When it ships, the Fusion version selector on the Launch page needs additional configuration to use your vendored Fusion files.

The compatibility catalog isn't released as of Platform v26.2.5. This section will be updated when a Platform version that supports the catalog is released.


### Troubleshooting

Common issues and solutions:

- If access is denied:
    - Check VPC endpoint and bucket policies
    - Check Compute Environment IAM permissions
- Verify HTTPS is being used for all S3 URLs
- Ensure the gzipDigest and tarDigest values match the original file
