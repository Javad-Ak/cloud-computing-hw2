# Presentation day walkthrough

Run the commands in PowerShell 7 from the repository root. Start Docker Desktop in Linux container mode and have Python 3.12 available. The local demo uses ports 8000 and 9090. Keep the same PowerShell session for the Compose project names and queue URL.

## 1. Inspect and run the prebuilt image

```powershell
docker pull gosonic/sonic:latest
docker image history gosonic/sonic:latest
docker image inspect gosonic/sonic:latest --format '{{json .Config.ExposedPorts}}'
docker run -d -P --name hw2-demo-sonic gosonic/sonic:latest
docker logs hw2-demo-sonic
docker port hw2-demo-sonic
docker rm -f hw2-demo-sonic
```

Show the image layers, Sonic startup logs, and the host mapping for the exposed port.

## 2. Compare the full and slim images and show layer caching

```powershell
docker build --progress=plain -t hw2-demo-full ./part1
docker build --progress=plain -f part1/Dockerfile.slim -t hw2-demo-slim ./part1
docker build --progress=plain -f part1/Dockerfile.slim -t hw2-demo-slim ./part1
docker image ls --filter 'reference=hw2-demo-*'
docker run --rm hw2-demo-full
docker run --rm hw2-demo-slim
docker pull ghcr.io/javad-ak/cc-hello:slim
docker run --rm ghcr.io/javad-ak/cc-hello:slim
```

Point out the cached steps on the repeated build, compare the image sizes, and show that both local images print the student details and welcome message. The GHCR image runs the published version.

## 3. Show the difference between COPY and a BuildKit secret

```powershell
docker build -f part1/secrets/Dockerfile.leaky -t hw2-demo-leaky ./part1/secrets
docker build --no-cache -f part1/secrets/Dockerfile.secret --secret 'id=demo,src=part1/secrets/secret.txt' -t hw2-demo-safe ./part1/secrets
docker run --rm hw2-demo-leaky
docker run --rm hw2-demo-safe
docker image history --no-trunc hw2-demo-leaky
docker image history --no-trunc hw2-demo-safe
```

Both containers print `secret exists: False`. In the leaky image, the history shows a `COPY` layer followed by removal, so the file is absent from the final filesystem but remains in the earlier layer. In the safe build, BuildKit mounts the demo secret only for the build step.

## 4. Run the tests and start three file-backed replicas

```powershell
Set-Location part2
python -m pip install -r requirements-dev.txt
python -m pytest

$env:APP_PORT = '8000'
$queue = 'http://localhost:8000'
$demoId = Get-Date -Format 'yyyyMMddHHmmss'
$fileDemo = "hw2-file-demo-$demoId"
$redisDemo = "hw2-redis-demo-$demoId"

docker compose -p $fileDemo up -d --build --scale app=3 --wait
docker compose -p $fileDemo restart proxy
docker compose -p $fileDemo ps
curl.exe -fi --retry 5 --retry-all-errors --retry-delay 1 "$queue/health"
```

Expect 13 passing tests, three app replicas, one proxy, and HTTP 200 with body `ok`. The unique project names give each demo its own containers and volumes.

## 5. Verify the API, load balancing, and concurrency

```powershell
$ali = @{ name = 'Ali' } | ConvertTo-Json -Compress
$sara = @{ name = 'Sara' } | ConvertTo-Json -Compress
Invoke-RestMethod "$queue/join" -Method Post -ContentType 'application/json' -Body $ali
Invoke-RestMethod "$queue/join" -Method Post -ContentType 'application/json' -Body $sara
curl.exe -i -X POST "$queue/next"
curl.exe -i -X POST "$queue/next"
curl.exe -i -X POST "$queue/next"
Invoke-WebRequest "$queue/join" -Method Post -ContentType 'application/json' -Body '{}' -SkipHttpErrorCheck | Select-Object StatusCode, Content

python tools/concurrent_join.py --url $queue --drain
docker compose -p $fileDemo logs --tail=30 proxy
```

The joins return tickets `1` and `2`. The next three calls return `Ali`, `Sara`, then HTTP 404 with `empty`. The request without a name returns HTTP 400 with `invalid`.

The concurrent test should report `passed: true`, 200 successful joins, 200 names drained, and no duplicate or missing tickets. Show three distinct upstream addresses in the Nginx logs. Explain how the file lock serializes updates across replicas and how atomic replacement prevents readers from seeing partially written files.

## 6. Verify file volume persistence

```powershell
Invoke-RestMethod "$queue/join" -Method Post -ContentType 'application/json' -Body $ali
docker compose -p $fileDemo rm -s -f app
docker compose -p $fileDemo up -d --scale app=3 --wait
docker compose -p $fileDemo restart proxy
curl.exe -fi --retry 5 --retry-all-errors --retry-delay 1 "$queue/health"
curl.exe -i -X POST "$queue/next"
docker compose -p $fileDemo down --volumes
```

The join returns ticket `1`. After the app containers are recreated, `/next` still returns `Ali` from the demo volume. The final command removes that demo's volume and frees port 8000.

## 7. Verify CI, the published image, and Pages rollback

1. Open a successful `main` run for **CI/CD Pipeline**. Show the lint, test, build, push, pages, and tag jobs. Point out the Docker image artifact in **build**, the release tag in **tag**, and the matching image tags in **push**. [GitHub Actions](https://github.com/Javad-Ak/cloud-computing-hw2/actions)
2. Verify that the published image pulls and show the version rendered on Pages. Record that version before the rollback. [Published site](https://javad-ak.github.io/cloud-computing-hw2/)

   ```powershell
   docker pull ghcr.io/javad-ak/lab-queue:latest
   git fetch --tags
   git tag --sort=-creatordate
   ```

3. Pick an older tag with a different page sentence. Compare its source with the current version using `git show 'TAG:part2/site/index.html'`, substituting the actual tag for `TAG`.
4. Open **Actions → Manual Deploy Tag to Pages → Run workflow**, enter the older tag, and wait for success. Reload Pages and verify both the version and sentence against the older tag.
5. Run the same workflow with the version you recorded in step 2. Wait for success and verify that Pages displays the restored version and sentence.

## 8. Verify Redis concurrency and persistence

Continue from `part2`. The file-backed stack must be down so the bonus proxy can bind port 8000.

```powershell
$env:QUEUE_BACKEND = 'redis'
$env:REDIS_URL = 'redis://db:6379/0'
docker compose -p $redisDemo -f compose.bonus.yaml up -d --build --scale app=3 --wait
docker compose -p $redisDemo -f compose.bonus.yaml restart proxy
docker compose -p $redisDemo -f compose.bonus.yaml ps
curl.exe -fi --retry 5 --retry-all-errors --retry-delay 1 "$queue/health"
python tools/concurrent_join.py --url $queue --drain

Invoke-RestMethod "$queue/join" -Method Post -ContentType 'application/json' -Body $ali
docker compose -p $redisDemo -f compose.bonus.yaml exec -T db redis-cli CONFIG GET appendonly
docker compose -p $redisDemo -f compose.bonus.yaml rm -s -f db
docker compose -p $redisDemo -f compose.bonus.yaml up -d --wait db
curl.exe -i -X POST "$queue/next"
```

Expect the same passing 200-request report, `appendonly` set to `yes`, and `Ali` returned after Redis is recreated with the same volume.

## 9. Verify Prometheus and clean up

1. Wait for at least two scrapes. On the [Prometheus targets page](http://localhost:9090/targets), show three `app` targets and one `db` exporter target marked `UP`.
2. Run the concurrency command again to generate traffic. Query the metrics below in the [Prometheus query UI](http://localhost:9090/query). The final empty-queue probe generates a 404 for the error-rate graph. Use a short graph range around the test.

| What to show | PromQL |
| --- | --- |
| HTTP requests per second | `sum(rate(http_requests_total{job="app",route!="/metrics"}[1m]))` |
| HTTP errors per second by status | `sum by (status) (rate(http_requests_total{job="app",status=~"4..\|5.."}[1m]))` |
| Average HTTP latency in seconds | `sum(rate(http_request_duration_seconds_sum{job="app",route!="/metrics"}[1m])) / sum(rate(http_request_duration_seconds_count{job="app",route!="/metrics"}[1m]))` |
| 95th-percentile HTTP latency in seconds | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{job="app",route!="/metrics"}[1m])))` |
| Redis health and command rate | `redis_up` and `rate(redis_commands_processed_total[1m])` |

If you want to show the queue gauge, join one name, wait one scrape interval, and query `queue_length`. Take the name back out and wait for the next scrape to show the gauge returning to zero.

```powershell
docker compose -p $redisDemo -f compose.bonus.yaml down --volumes
Set-Location ..
```
