Build go binary lambda.

```bash
bazel build //api/versait --enable_bzlmod=false --enable_workspace=true
```

Deploy to AWS.

```bash
serverless deploy --config serverless-versait.yml
```