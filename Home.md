# Introduction

Dot is a minimal CI system that is local first. It uses docker to run jobs defined in `dot.yml` file.

The `dot.yml` file mainly has 2 sections:
1. `stages`
2. `jobs`

Stages contain jobs. Each stage can have multiple jobs and each job must have one stage. Jobs defined in a stage run concurrently. Stages are executed in-order, as specified in the `stages` array.

```yaml
stages:
  - test
  - security
  - build
```

Jobs define the actual process. A job is the basic unit of dot.
```yaml
jobs:
  - name: Run checks
    stage: security
    image: "docker.io/golangci/golangci-lint:latest"
    variables:
      - TEST: true
    script:
      - golangci-lint run ./...
    condition: TEST
```

A job definition can contain:
* `stage`: Stage that the job belongs to. This stage should be defined under `stages`.
* `script`: An array of commands to execute. These are executed using `sh` in the docker container.
* `entrypoint`: Optionally, an entrypoint can be specified to override the default entrypoint in a docker image.
* `image`: Docker image that will be used to run the scripts.
* `variables`: An array of key-value pairs. These variables are available inside `script` and `condition`.
* `condition`: Dot uses [expr](https://github.com/expr-lang/expr) to evaluate conditions. The job is executed only if the condition evaluates to `true`.
