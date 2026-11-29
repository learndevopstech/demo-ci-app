# demo-ci-app
A small CI/CD practice project: a Bash health-check script with automated tests, packaged as a Docker image and built, tested and published by a Jenkins pipeline, with a GitHub Actions workflow and a Docker Compose setup.
## What it does
- `app/healthcheck.sh` checks disk usage against a threshold, and can check that URLs respond.
- `tests/test_healthcheck.sh` tests success, failure, `-h` help and unreachable-URL cases.
- `tests/test_docker_network.sh` checks that the health check reaches a web container by name on a Docker network, and fails when that container is stopped (needs Docker and the `demo-ci-app:1.0` image).
## Run it locally
    bash tests/test_healthcheck.sh
    bash app/healthcheck.sh 80
    bash app/healthcheck.sh -h
## Docker
The `Dockerfile` is a multi-stage build: a `test` stage runs the unit tests during the build, and the final image runs as a non-root user.

    docker build -t demo-ci-app:1.0 .
    docker run --rm demo-ci-app:1.0                  # threshold 80
    docker run --rm demo-ci-app:1.0 90 https://example.com
    docker build --target test -t demo-ci-app:test . # run only the unit tests

The published image can be run without building it:

    docker run --rm learndevopstech/demo-ci-app:latest 90
## Docker Compose
    docker compose up -d web                         # web server on http://localhost:8081
    docker compose run --rm checker                  # health check against the web service
    THRESHOLD=0 docker compose run --rm checker      # fails on purpose
    docker compose --profile test run --rm --no-deps tests
    docker compose down
## CI/CD
- `Jenkinsfile`: Lint, Test, Health check (with a THRESHOLD build parameter), Package (saved as a build artifact), Docker Build (including the `--target test` unit-test build), Docker Test (smoke run and a check that the image does not run as root) and Docker Push. The push runs only on `main`, to Docker Hub as `learndevopstech/demo-ci-app:<build number>` and `:latest`, using the Jenkins credential `dockerhub-creds`. Concurrent builds are disabled and images are cleaned up after each build.
- `.github/workflows/ci.yml`: the same Lint, Test, Health check and Package stages on GitHub Actions (the Docker stages run in Jenkins only).
## Environment
Ubuntu Server in VirtualBox, accessed over SSH, with Jenkins and Docker installed on the VM. The image is published on Docker Hub as `learndevopstech/demo-ci-app`.
## What I practised
Git branching, Pull Requests, merge conflicts, revert and reset, Jenkins pipelines (Poll SCM, Multibranch), Docker (images, multi-stage Dockerfile, non-root user, networks, volumes, Compose, health checks, limits, troubleshooting), credentials, and diagnosing failed builds from logs.
