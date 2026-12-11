# AWS: Host the interactive download API on ECS Express Mode

The interactive download page on https://oeps.healthyregions.org calls a Flask API. Production Explorer runs on Netlify. Netlify functions cannot host this API, so Flask runs on Amazon ECS Express Mode in the University of Illinois AWS account.

The public Download page does not link to `/download/interactive` yet. That link is issue #424. Do not add it until that issue is done.

## What is running

| Item | Value |
| --- | --- |
| AWS account | `uiuc-ggis-oeps` (`195729562362`) |
| Region | `us-east-2` (US East, Ohio) |
| Login | https://aws.illinois.edu/ — choose **Log in to AWS**, not GovCloud |
| Cluster | `default` |
| Service | `oeps-backend-911f` |
| ECR image | `195729562362.dkr.ecr.us-east-2.amazonaws.com/oeps-backend:latest` |
| Container port | `8080` |
| Health check | `GET /` returns `ok` |
| Public API | https://oe-50289c7468c24505aef53786645e41fa.ecs.us-east-2.on.aws |
| Netlify variable | `OEPS_BACKEND_URL` = that public API origin, with no path |

Do not use the older SDOH account `uiuc-herop-sdohplace` (`076423554876`). The CLI profile for this account is `oeps`. Do not overwrite the default AWS CLI profile.

```powershell
aws login --profile oeps --region us-east-2
aws sts get-caller-identity --profile oeps --region us-east-2
```

The caller should be `arn:aws:sts::195729562362:assumed-role/Admins/...`.

## Why ECS Express Mode

App Runner does not accept new customers after 2026-04-30. This account was created after that date. AWS points new container apps to ECS Express Mode.

Express Mode creates the cluster, load balancer, TLS certificate, target group, and scaling. The task runs as Fargate, `x86_64`, because the image is built for `linux/amd64`.

Roles created with the service:

- Task execution role: `ecsTaskExecutionRole`
- Infrastructure role: `ecsInfrastructureRoleForExpressServices`

The first create failed and rolled back. The infrastructure role existed, but provisioning ran before IAM had finished applying it. Updating the same service a few minutes later succeeded. A spinning deployment after **Update** is normal: the new task starts, becomes healthy, and only then is the old task removed.

Leave **Task role** empty. Leave **Command** empty. The console placeholder `echo,hello world` is not a command. If that text is actually typed into the box, the container will not start Flask.

## Image

Build from `backend/` on a machine with Docker Desktop running.

```powershell
cd backend
docker build --platform linux/amd64 -t oeps-backend:latest .
```

`backend/Dockerfile` listens on `0.0.0.0:8080`. The image user is `herop`, which cannot bind port 80. Flask 2.0.3 has no `--app` flag, so the image sets `FLASK_APP=oeps` and runs `flask run`.

`backend/.dockerignore` must exclude:

- `.env` (a baked-in local credential path makes BigQuery ignore the ECS variables)
- `.temp`
- `oeps/data/tables`
- `oeps/data/package_rules`

Keep `oeps/data/zcta_state_crosswalk.json`. The interactive state filter needs it. CSV tables are not in the image. Queries go to BigQuery project `oeps-391119`, dataset `tabular`. The image is large because `pip install .` installs the geospatial stack, not because the CSVs were copied.

`GET /` is registered in `backend/oeps/__init__.py` and returns `ok`. The only other HTTP route is `POST /api/interactive-download`. A health check against that POST route would get 405 and fail.

On this Windows machine, `docker login` to ECR fails with `The stub received bad data` because Docker Desktop's credential helper cannot store the long ECR token. Push with a temporary Docker config that has only the ECR auth entry and no `credsStore`. Do not print the password. Delete the temp directory after the push.

```powershell
$password = aws ecr get-login-password --profile oeps --region us-east-2
$auth = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("AWS:$password"))
$dir = Join-Path $env:TEMP ("docker-ecr-" + [guid]::NewGuid().ToString("n"))
New-Item -ItemType Directory -Path $dir | Out-Null
'{"auths":{"195729562362.dkr.ecr.us-east-2.amazonaws.com":{"auth":"' + $auth + '"}}}' |
  Set-Content -Path (Join-Path $dir "config.json") -Encoding ascii -NoNewline
$env:DOCKER_CONFIG = $dir
docker tag oeps-backend:latest 195729562362.dkr.ecr.us-east-2.amazonaws.com/oeps-backend:latest
docker push 195729562362.dkr.ecr.us-east-2.amazonaws.com/oeps-backend:latest
Remove-Item -Recurse -Force $dir
Remove-Item Env:DOCKER_CONFIG
```

After a push, open the Express service and choose **Update**. Keep the image URI on the `:latest` tag. Do not open **Additional configurations** unless an environment variable is changing. **Update** starts a new task, which pulls the new image.

Service page:

https://us-east-2.console.aws.amazon.com/ecs/v2/clusters/default/express-services/oeps-backend-911f?region=us-east-2

## BigQuery credentials

Local development uses `BQ_CREDENTIALS_FILE_PATH` in `backend/.env`. That Windows path does not exist in the container. The task therefore uses the split `BQ_CREDENTIALS_*` variables. Values come from the service-account JSON. Do not commit that file, and do not paste the private key into git, chat, or this wiki.

Set these as plain environment variables:

- `BQ_PROJECT_ID`
- `BQ_CREDENTIALS_CLIENT_EMAIL`
- `BQ_CREDENTIALS_CLIENT_ID`
- `BQ_CREDENTIALS_AUTH_URI`
- `BQ_CREDENTIALS_TOKEN_URI`
- `BQ_CREDENTIALS_AUTH_PROVIDER_X509_CERT_URL`
- `BQ_CREDENTIALS_CLIENT_X509_CERT_URL`
- `BQ_CREDENTIALS_UNIVERSE_DOMAIN`
- `BQ_CREDENTIALS_PRIVATE_KEY_ID`
- `BQ_CREDENTIALS_PRIVATE_KEY`

`type` is hard-coded to `service_account` in code. Do not set `BQ_CREDENTIALS_FILE_PATH` on the task.

The Express Mode value box is one line, so the PEM is stored with the two characters `\` and `n` instead of real line breaks. `get_credentials()` in `backend/oeps/clients/bigquery.py` turns those into newlines before Google auth. The image must include that code. A one-line key without that replacement fails.

A Secrets Manager secret named `oeps-bq-private-key` was created in `us-east-2` as a placeholder for the PEM. The running task does not read it. The key is the plain `BQ_CREDENTIALS_PRIVATE_KEY` variable above.

## Netlify

Explorer site: Netlify project `oeps` (https://oeps.healthyregions.org), repository `healthyregions/oeps`.

Environment variable, all scopes, same value for every deploy context:

```
OEPS_BACKEND_URL=https://oe-50289c7468c24505aef53786645e41fa.ecs.us-east-2.on.aws
```

No trailing path. The Next.js route `explorer/pages/api/interactive-download.js` appends `/api/interactive-download`.

Changing the variable does nothing until the site is deployed again. On the Deploys page choose **Trigger deploy**, then **Deploy project**. Do not choose **Deploy project without cache** unless a normal deploy fails.

## Check

Health:

```
https://oe-50289c7468c24505aef53786645e41fa.ecs.us-east-2.on.aws/
```

The body is `ok`.

Production page, still unlinked from Data Access:

```
https://oeps.healthyregions.org/download/interactive
```

A working check is year `2023`, scale `County`, variable `MedInc`. The response is `oeps-county-2023-subset.zip` with 3144 CSV rows.

A 500 that mentions `BQ_CREDENTIALS_FILE_PATH` or a path under `credentials\` means an old image is still running, or `.env` was copied into the image. Push a new image built with the `.dockerignore` above and update the service. Wait until only the new task is receiving traffic before testing again.

All the works related to his is in https://github.com/healthyregions/oeps/issues/421