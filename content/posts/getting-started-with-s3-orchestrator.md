---
title: "Getting Started with s3-orchestrator"
date: 2026-12-25
description: "What s3-orchestrator is, and how to run it in front of Cloudflare R2 and Backblaze B2, create buckets and keys by hand or with Terraform, and keep reading files when a provider fails."
links:
  - { label: "Project page", url: "https://s3-orchestrator.munchbox.cc/" }
  - { label: "Source on GitHub", url: "https://github.com/afreidah/s3-orchestrator" }
  - { label: "Terraform provider", url: "https://registry.terraform.io/providers/afreidah/s3-orchestrator/latest/docs" }
---

[s3-orchestrator](https://s3-orchestrator.munchbox.cc/) is a single S3 endpoint in front of any number of S3-compatible storage providers. Apps use it like any S3 server. It decides which provider stores each file, records where every file is, keeps each provider under its limits, and can keep copies on several providers so reads still work when one fails. This post sets it up in front of Cloudflare R2 and Backblaze B2.

<svg class="flow" width="714" height="132" style="display:block;max-width:100%;height:auto;margin:20px 0 24px" viewBox="0 0 714 132" role="img" aria-labelledby="ov-t ov-d" xmlns="http://www.w3.org/2000/svg">
  <title id="ov-t">s3-orchestrator in front of two providers</title>
  <desc id="ov-d">Clients send S3 requests to s3-orchestrator, which keeps a SQLite database of where every copy is stored. It stores each object in a Cloudflare R2 bucket named s3o-demo and a Backblaze B2 bucket named s3o-demo-f6b955.</desc>
  <style>
    .flow text { font-family: inherit; }
    .flow .lbl  { font-size: 16px; font-weight: 600; fill: var(--fg); }
    .flow .sub  { font-size: 14px; fill: var(--muted); }
    .flow .mono { font-size: 13.5px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; fill: var(--muted); }
    .flow .box  { fill: var(--card); stroke: var(--border); stroke-width: 1.5; }
    .flow .ok   { fill: var(--card); stroke: var(--accent); stroke-width: 1.5; }
    .flow .ln   { fill: none; stroke: var(--accent); stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
  </style>
  <defs>
    <marker id="ova" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0l10 5-10 5z" fill="var(--accent)"/></marker>
  </defs>
  <rect x="1" y="34" width="170" height="64" rx="10" class="box"/>
  <text x="17" y="60" class="lbl">Clients</text>
  <text x="17" y="82" class="sub">any S3 tool</text>
  <path class="ln" marker-end="url(#ova)" d="M171 66H259"/>
  <text x="192" y="56" class="sub">S3 API</text>
  <rect x="261" y="34" width="200" height="64" rx="10" class="ok"/>
  <text x="277" y="60" class="lbl">s3-orchestrator</text>
  <text x="277" y="82" class="sub">+ SQLite database</text>
  <path class="ln" marker-end="url(#ova)" d="M461 66H495V31H540"/>
  <path class="ln" marker-end="url(#ova)" d="M495 66V101H540"/>
  <rect x="542" y="4" width="170" height="54" rx="10" class="box"/>
  <text x="558" y="27" class="lbl">Cloudflare R2</text>
  <text x="558" y="47" class="mono">s3o-demo</text>
  <rect x="542" y="74" width="170" height="54" rx="10" class="box"/>
  <text x="558" y="97" class="lbl">Backblaze B2</text>
  <text x="558" y="117" class="mono">s3o-demo-f6b955</text>
</svg>

Each provider is a **backend**. By default the orchestrator stores each file once, on one backend. Replication keeps more copies, up to one per backend, so with more backends you can keep more copies. This setup keeps two, so every file is on both R2 and B2. A read uses one copy and tries the other if that fails.

## What you need

- A Linux machine (amd64 or arm64), or Docker on any machine.
- The AWS CLI.
- Terraform or OpenTofu.
- A Cloudflare account with R2 turned on, and a Backblaze account.

## Provider buckets

The orchestrator stores files in buckets that already exist at the providers. It doesn't create them, so create one at each provider first, with a key that can read and write it.

**Cloudflare R2**

1. In the Cloudflare dashboard, open R2 and create a bucket. This one is `s3o-demo`.
2. Create an R2 API token with Object Read & Write, limited to that bucket.
3. Save the Access Key ID, the Secret Access Key, and the S3 endpoint, `https://<account-id>.r2.cloudflarestorage.com`. R2's region is always `auto`.

**Backblaze B2**

1. In the Backblaze dashboard, create a private bucket. B2 bucket names are shared by all accounts, so this one is `s3o-demo-f6b955`.
2. Under Application Keys, add a key that can only reach that bucket.
3. Save the keyID (the access key), the applicationKey (the secret), and the endpoint shown on the bucket, like `https://s3.us-east-005.backblazeb2.com`. The region is the part after `s3.`, here `us-east-005`.

## Installing

The server, the admin CLI and the terminal UI are one binary:

```console
$ VERSION=0.191.0
$ curl -LO https://github.com/afreidah/s3-orchestrator/releases/download/v${VERSION}/s3-orchestrator_${VERSION}_linux_amd64.tar.gz
$ tar -xzf s3-orchestrator_${VERSION}_linux_amd64.tar.gz s3-orchestrator
$ sudo mv s3-orchestrator /usr/local/bin/
$ s3-orchestrator version
s3-orchestrator 0.191.0 go1.27.4 linux/amd64
```

## Configuration

Put the secrets in `s3o.env`, so they stay out of the config file. Write one `KEY=value` per line with no quotes, so Docker can read the file too:

```bash
R2_ENDPOINT=https://<account-id>.r2.cloudflarestorage.com
R2_ACCESS_KEY_ID=<r2-access-key>
R2_SECRET_ACCESS_KEY=<r2-secret>
B2_ACCESS_KEY_ID=<b2-keyID>
B2_SECRET_ACCESS_KEY=<b2-applicationKey>

# You make these three up. To generate them:
#   ROOT_ACCESS_KEY_ID:     echo "AKIA$(openssl rand -hex 8 | tr a-z A-Z)"
#   ROOT_SECRET_ACCESS_KEY: openssl rand -base64 30
#   UI_SESSION_SECRET:      openssl rand -base64 32
ROOT_ACCESS_KEY_ID=<generated>
ROOT_SECRET_ACCESS_KEY=<generated>
UI_SESSION_SECRET=<generated>
```

Then create `config.yaml`. Each `${NAME}` is filled in from the environment when the server starts:

```yaml
# Where the server listens
server:
  listen_addr: "127.0.0.1:9000" # only this machine can reach it

# Where every object and copy is recorded
database:
  driver: sqlite # one local file, nothing to install
  path: "s3o.db"

# One entry per storage provider
backends:
  - name: r2                       # the name shown in output and logs
    endpoint: "${R2_ENDPOINT}"
    region: auto
    bucket: s3o-demo               # the bucket you created at R2
    access_key_id: "${R2_ACCESS_KEY_ID}"
    secret_access_key: "${R2_SECRET_ACCESS_KEY}"
    force_path_style: true         # bucket name in the URL path, not the hostname
    quota_bytes: 10000000000       # free tier: 10 GB stored
    unmetered: [DeleteObject, DeleteObjects, AbortMultipartUpload] # free at R2, so no limit charges them
    request_limits:                # free tier per month; past a limit, R2 gets no more of those requests
      - name: class_a
        operations: [PutObject, CopyObject, ListObjects, ListObjectsV2, CreateMultipartUpload, UploadPart, CompleteMultipartUpload, GetParts]
        limit: 1000000
      - name: class_b
        operations: [GetObject, HeadObject]
        limit: 10000000

  - name: b2
    endpoint: https://s3.us-east-005.backblazeb2.com
    region: us-east-005
    bucket: s3o-demo-f6b955
    access_key_id: "${B2_ACCESS_KEY_ID}"
    secret_access_key: "${B2_SECRET_ACCESS_KEY}"
    force_path_style: true
    quota_bytes: 10000000000       # free tier: 10 GB stored
    unsigned_payload: false        # buffer uploads so they can be retried when B2 answers 503

# How many copies of each object to keep
replication:
  factor: 2 # default is 1 (stored once); can't be more than the number of backends

# Upload every copy during the write
write_path:
  parallel_copies:
    enabled: true # without this, a background job makes the second copy later

# The admin key, used by the CLI, Terraform and the dashboard
auth:
  root:
    access_key_id: "${ROOT_ACCESS_KEY_ID}"
    secret_access_key: "${ROOT_SECRET_ACCESS_KEY}"

# The web dashboard, served at /ui
ui:
  enabled: true
  session_secret: "${UI_SESSION_SECRET}" # signs the login cookie
```

The buckets apps use, like `files`, aren't in this file. They're created after the server starts.

Load the secrets into the shell and check the file. `set -a` exports every variable the file sets:

```console
$ set -a; source s3o.env; set +a
$ s3-orchestrator validate -config config.yaml
config config.yaml: valid
  backends: 2
  buckets:  0
  routing:  pack
```

## Starting it

Start the server in one terminal. `tee` saves its log to `server.log`:

```console
$ s3-orchestrator -config config.yaml 2>&1 | tee server.log
{"time":"2026-12-25T01:46:39.146222211-08:00","level":"INFO","msg":"backend initialized","component":"di","backend":"r2","endpoint":"https://<account-id>.r2.cloudflarestorage.com","bucket":"s3o-demo"}
{"time":"2026-12-25T01:46:39.146231779-08:00","level":"INFO","msg":"backend initialized","component":"di","backend":"b2","endpoint":"https://s3.us-east-005.backblazeb2.com","bucket":"s3o-demo-f6b955"}
...
```

In a second terminal, give the admin CLI the server's address and the root key. The CLI, the terminal UI and Terraform all read these variables:

```console
$ set -a; source s3o.env; set +a
$ export S3O_ADMIN_ADDR=http://127.0.0.1:9000
$ export S3O_ACCESS_KEY_ID=$ROOT_ACCESS_KEY_ID
$ export S3O_SECRET_ACCESS_KEY=$ROOT_SECRET_ACCESS_KEY
$ s3-orchestrator admin status
Backend  Health   Refused  State  Used  Limit    Objects  API reqs  Ingress  Egress
-------  ------   -------  -----  ----  -----    -------  --------  -------  ------
r2       healthy  -        -      0 B   9.3 GiB  0        0         0 B      0 B
b2       healthy  -        -      0 B   9.3 GiB  0        0         0 B      0 B

Backend  Cycle              Usage             Used  Limit       Use%
-------  -----              -----             ----  -----       ----
r2       Dec 1 - Jan 1 UTC  egress            0 B   no limit    -
r2       Dec 1 - Jan 1 UTC  ingress           0 B   no limit    -
r2       Dec 1 - Jan 1 UTC  requests:class_a  0     1,000,000   0%
r2       Dec 1 - Jan 1 UTC  requests:class_b  0     10,000,000  0%
b2       Dec 1 - Jan 1 UTC  egress            0 B   no limit    -
b2       Dec 1 - Jan 1 UTC  ingress           0 B   no limit    -
b2       Dec 1 - Jan 1 UTC  requests          0     no limit    -
...
```

Both backends are healthy and empty. The CLI shows sizes in binary units, so 10 GB appears as 9.3 GiB. The second table counts this month's usage against each limit, including R2's two request classes.

### Or with Docker

The image runs the same server. Inside a container, `127.0.0.1` means the container itself, so change `listen_addr` in `config.yaml` to `"0.0.0.0:9000"`. Then run this from the directory with `config.yaml` and `s3o.env`:

```console
$ docker run -d --name s3o --user "$(id -u):$(id -g)" -p 127.0.0.1:9000:9000 --env-file s3o.env -v "$PWD:/etc/s3-orchestrator" -w /etc/s3-orchestrator ghcr.io/afreidah/s3-orchestrator:v0.191.0
Unable to find image 'ghcr.io/afreidah/s3-orchestrator:v0.191.0' locally
v0.191.0: Pulling from afreidah/s3-orchestrator
...
Status: Downloaded newer image for ghcr.io/afreidah/s3-orchestrator:v0.191.0
86acdc09e605dd491e6c9ad31d60aa46ebee84bf27b3ffbcbb9e17a03aa3f05c

$ docker logs s3o | grep 'backend initialized'
{"time":"2026-12-25T09:48:15.780906006Z","level":"INFO","msg":"backend initialized","component":"di","backend":"r2","endpoint":"https://<account-id>.r2.cloudflarestorage.com","bucket":"s3o-demo"}
{"time":"2026-12-25T09:48:15.780917879Z","level":"INFO","msg":"backend initialized","component":"di","backend":"b2","endpoint":"https://s3.us-east-005.backblazeb2.com","bucket":"s3o-demo-f6b955"}
```

- `-p 127.0.0.1:9000:9000` makes the server reachable at `127.0.0.1:9000`, from this machine only.
- `--env-file s3o.env` passes in the secrets.
- `-v` mounts this directory where the image looks for `config.yaml`, and `-w` runs the server there, so `s3o.db` is saved next to it.
- `--user` runs the server as you, so it can write `s3o.db`.

The CLI, Terraform and the AWS CLI reach the container at `127.0.0.1:9000` like before. Use `docker logs s3o` wherever this post reads `server.log`. Without the Linux binary, as on macOS, run the CLI inside the container:

```console
$ docker exec -e S3O_ACCESS_KEY_ID=$ROOT_ACCESS_KEY_ID -e S3O_SECRET_ACCESS_KEY=$ROOT_SECRET_ACCESS_KEY s3o s3-orchestrator admin status
Backend  Health   Refused  State  Used  Limit    Objects  API reqs  Ingress  Egress
-------  ------   -------  -----  ----  -----    -------  --------  -------  ------
r2       healthy  -        -      0 B   9.3 GiB  0        0         0 B      0 B
b2       healthy  -        -      0 B   9.3 GiB  0        0         0 B      0 B
...
```

The address comes from `config.yaml`, but the key has to be passed in with `-e`. For the terminal UI, add `-it` and use `tui` in place of `admin status`.

## Buckets and keys for apps

There are two kinds of bucket:

- **Provider buckets** are the real buckets you created at R2 and B2. They're in the config, and only the orchestrator uses them.
- **Virtual buckets** are the buckets apps use, like `s3://files/hostname`. They exist only inside the orchestrator, and their files are stored in the provider buckets.

An app using a virtual bucket also needs:

- **User**: one per app.
- **Keypair**: what the user signs requests with.
- **Grant**: what the user may do in a bucket, like `list`, `read` and `write`.

You can create all of this by hand or with Terraform. Below, `files` is made by hand and `backups` with Terraform.

## By hand

Create the bucket and the user:

```console
$ s3-orchestrator admin bucket create -name files
bucket: files
status: ok

$ s3-orchestrator admin user create -name app
status: ok
user_id: user-n6mn7fi3nvn2dr3xm6wa
user_name: app
```

Use that `user_id` to give the user a keypair:

```console
$ s3-orchestrator admin credential issue -user user-n6mn7fi3nvn2dr3xm6wa -label app
access_key_id:     NJQTOCLU2HHJR3RNBENQ
secret_access_key: <secret>
user_id:           user-n6mn7fi3nvn2dr3xm6wa

The secret is not stored anywhere it can be read back. Capture it now.
```

Save the secret now, because it isn't shown again. Then let the user list, read and write `files`:

```console
$ s3-orchestrator admin grant add -user user-n6mn7fi3nvn2dr3xm6wa -name files -permissions list,read,write
resource: bucket:files
status: ok
user_id: user-n6mn7fi3nvn2dr3xm6wa

$ s3-orchestrator admin user list
User ID                    Name  Grants                                                      Source
-------                    ----  ------                                                      ------
config:root                root  bucket:*(all) backend:*(admin-all) orchestrator(admin-all)  config
user-n6mn7fi3nvn2dr3xm6wa  app   bucket:files(list,read,write)                               store
```

`root` comes from the config file and can do everything. `app` can only use `files`.

## With Terraform

The same four things, as Terraform resources. In a new directory, create `main.tf`:

```hcl
terraform {
  required_providers {
    s3orchestrator = {
      source  = "afreidah/s3-orchestrator"
      version = "~> 0.189"
    }
  }
}

# Reads S3O_ADMIN_ADDR, S3O_ACCESS_KEY_ID and S3O_SECRET_ACCESS_KEY.
provider "s3orchestrator" {}

resource "s3orchestrator_bucket" "backups" {
  name = "backups"
}

resource "s3orchestrator_user" "backup_job" {
  name = "backup-job"
}

resource "s3orchestrator_credential" "backup_job" {
  user_id = s3orchestrator_user.backup_job.id
  label   = "backup job"
}

resource "s3orchestrator_grant" "backup_job" {
  user_id     = s3orchestrator_user.backup_job.id
  name        = s3orchestrator_bucket.backups.name
  permissions = ["list", "read", "write"]
}

output "access_key_id" {
  value = s3orchestrator_credential.backup_job.access_key_id
}

output "secret_access_key" {
  value     = s3orchestrator_credential.backup_job.secret_access_key
  sensitive = true
}
```

The provider reads the same `S3O_*` variables as the CLI, so run Terraform in that terminal:

```console
$ terraform init
...
- Installed afreidah/s3-orchestrator v0.189.0 (self-signed, key ID BE5D0F3340563A65)
...
Terraform has been successfully initialized!

$ terraform apply
...
Plan: 4 to add, 0 to change, 0 to destroy.
...
  Enter a value: yes

s3orchestrator_user.backup_job: Creating...
s3orchestrator_bucket.backups: Creating...
s3orchestrator_user.backup_job: Creation complete after 0s [id=user-z725lolvddz2gnre3y4q]
s3orchestrator_bucket.backups: Creation complete after 0s [name=backups]
s3orchestrator_credential.backup_job: Creating...
s3orchestrator_grant.backup_job: Creating...
s3orchestrator_credential.backup_job: Creation complete after 0s [id=KWYGF3RPIZVGET667EZA]
s3orchestrator_grant.backup_job: Creation complete after 0s [id=user-z725lolvddz2gnre3y4q/bucket/backups]

Apply complete! Resources: 4 added, 0 changed, 0 destroyed.

Outputs:

access_key_id = "KWYGF3RPIZVGET667EZA"
secret_access_key = <sensitive>
```

Terraform keeps the secret in its state file, so protect that file like a password. `terraform output -raw secret_access_key` prints it.

Both buckets now exist:

```console
$ s3-orchestrator admin bucket list
Bucket   Multipart  Stored form     Factor       Source
------   ---------  -----------     ------       ------
backups  no limit   none (default)  2 (default)  store
files    no limit   none (default)  2 (default)  store
```

## Uploading files

Any S3 client works. The AWS CLI needs `--endpoint-url` to send requests to the orchestrator instead of Amazon. It also requires a region, and `us-east-1` works. Upload `/etc/hostname` with the `app` key:

```console
$ export AWS_ACCESS_KEY_ID=NJQTOCLU2HHJR3RNBENQ
$ export AWS_SECRET_ACCESS_KEY=<secret>
$ export AWS_REGION=us-east-1
$ aws --endpoint-url http://127.0.0.1:9000 s3 cp /etc/hostname s3://files/
upload: ../../etc/hostname to s3://files/hostname

$ aws --endpoint-url http://127.0.0.1:9000 s3 ls s3://files/
2026-12-25 01:49:29         10 hostname
```

Then back up `/etc/hosts` with the Terraform key, from the Terraform directory:

```console
$ export AWS_ACCESS_KEY_ID=$(terraform output -raw access_key_id)
$ export AWS_SECRET_ACCESS_KEY=$(terraform output -raw secret_access_key)
$ aws --endpoint-url http://127.0.0.1:9000 s3 cp /etc/hosts s3://backups/
upload: ../../etc/hosts to s3://backups/hosts

$ aws --endpoint-url http://127.0.0.1:9000 s3 ls s3://backups/
2026-12-25 01:49:30        741 hosts

$ aws --endpoint-url http://127.0.0.1:9000 s3 ls s3://files/

An error occurred (AccessDenied) when calling the ListObjectsV2 operation: Access denied
```

The last command fails because `backup-job` has no grant on `files`.

## Where the copies went

List each provider's bucket directly, with that provider's key:

```console
$ aws --endpoint-url https://<account-id>.r2.cloudflarestorage.com s3 ls --recursive s3://s3o-demo/
2026-12-25 01:49:30        741 backups/hosts!46b831cf467b6f52ccb7241499fd2f45
2026-12-25 01:49:29         10 files/hostname!bcadda708de122690557991ed90cfddf

$ aws --endpoint-url https://s3.us-east-005.backblazeb2.com s3 ls --recursive s3://s3o-demo-f6b955/
2026-12-25 01:49:30        741 backups/hosts!79ac96c9f58c27c528ea8104259cd0a7
2026-12-25 01:49:29         10 files/hostname!5531d5520fe75c18a65796dd9dbb7314
```

Both files are on both providers. The orchestrator adds a `!` and an ID to each copy's name, so uploading a new version never overwrites a copy that someone is still reading.

## Dashboard

Open `http://127.0.0.1:9000/ui` and log in with the root key.

![The dashboard's storage summary and backends table, showing r2 and b2 each holding 751 B in 2 objects](/images/posts/s3o-getting-started/dashboard-backends.png "Total storage across both backends, and each backend's usage against its quota.")

![The dashboard's object browser with backups and files expanded, each file listed as stored on b2 and r2](/images/posts/s3o-getting-started/dashboard-objects.png "The object browser. Each file lists the backends that hold a copy.")

## Terminal UI

`s3-orchestrator tui` shows the same information in the terminal. It uses the same `S3O_*` variables as the CLI:

```console
$ s3-orchestrator tui
```

![The terminal UI's Dashboard: fleet storage, replication factor 2 with nothing under or over, and a block per backend showing r2 and b2 healthy with r2's two request classes](/images/posts/s3o-getting-started/tui-dashboard.png "The Dashboard: totals at the top, then one block per backend.")

Press `f` for Files, open `files/`, then open `hostname` to see its copies:

![The terminal UI inspector for files/hostname, listing its two copies on r2 and b2](/images/posts/s3o-getting-started/tui-inspect.png "The inspector, listing every copy of one file.")

Press `?` for help and `q` to quit.

## Failover

To break R2 on purpose, stop the server with `ctrl+c` and start it again with a wrong R2 secret:

```console
$ R2_SECRET_ACCESS_KEY=wrong-secret s3-orchestrator -config config.yaml 2>&1 | tee server.log
```

With Docker, run `docker rm -f s3o`, then the same `docker run` with `-e R2_SECRET_ACCESS_KEY=wrong-secret` added before the image name. `-e` overrides the value in `--env-file`.

With the `app` key, read the file straight to the terminal (the `-` means standard output):

```console
$ aws --endpoint-url http://127.0.0.1:9000 s3 cp s3://files/hostname -
stinkbook
```

The read worked even though R2 refused it. The server log shows what happened:

```console
$ grep 'copy failed' server.log | jq '{level, msg, key, failed_backend}'
{
  "level": "WARN",
  "msg": "GetObject: copy failed, trying next",
  "key": "files/hostname",
  "failed_backend": "r2"
}
```

The orchestrator tried the R2 copy first, got an error, and read the B2 copy instead. The client never saw the error.

Restart with the right secret to fix R2.

## Next steps

- [Free tiers guide](https://s3-orchestrator.munchbox.cc/guides/maximizing-free-tiers/): set request and egress limits per provider to stay inside each free tier.
- [Terraform guide](https://s3-orchestrator.munchbox.cc/guides/terraform-provider/): use keys from a secret store, and set up many apps at once.
- [Replication guide](https://s3-orchestrator.munchbox.cc/guides/replication-guide/): how copies are placed, and what they cost.
- [Terminal UI guide](https://s3-orchestrator.munchbox.cc/guides/tui-object-browser/): every view and key.
- [Routing S3 Egress Through a Cloudflare Worker](/posts/s3-egress-through-a-cloudflare-worker/): how I avoid egress charges on three providers.
