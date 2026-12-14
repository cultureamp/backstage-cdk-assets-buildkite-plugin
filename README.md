# backstage-cdk-assets-buildkite-plugin

Simply provides a `post-checkout` hook to enable Backstage `catalog-info.yaml` files to be copied
into our `ops` CDK directory prior to it being built into a Docker image using `docker-compose` plugin

## Example

Add the `cultureamp/backstage-cdk-assets` plugin to your existing CDK build step in your `pipeline.yml`, prior to the `docker-compose` plugin:

```yaml
steps:
- plugins:
  - cultureamp/backstage-cdk-assets#v1.1.1:
  - docker-compose#v3.8.0:
      build: cdk
      config: docker-compose.ci.yml
```

By default the plugin assumes your CDK project is at `ops` and will copy
Backstage files into a `.backstage` directory within. Configure the source and
destination paths with the `source` and `dest` parameters respectively:

```yaml
steps:
- plugins:
  - cultureamp/backstage-cdk-assets#v1.1.1:
      source: asset     # assets copied from ./asset
      dest: ops/cdk     # assets copied into ./ops/cdk/.backstage
  - docker-compose#v3.8.0:
      build: cdk
      config: docker-compose.ci.yml
```

## Developing

To run the tests:

```sh
docker-compose run --rm tests
```

To run linting:

```sh
docker-compose run --rm lint
```

### Secret scanning

Two [TruffleHog](https://github.com/trufflesecurity/trufflehog) hooks, configured in `.pre-commit-config.yaml`, stop secrets before they leave your machine:

- On commit, `trufflehog filesystem` scans the files being committed.
- On push, `trufflehog git` scans the commits being pushed, so a secret committed with `--no-verify` and deleted later is still caught.

Both fail on any secret-shaped value, verified or not, and `detect-private-key` runs alongside them. This repo has no devbox, so install the hooks once, and commit and push from a shell where `trufflehog` is on your `PATH` (for example `brew install trufflehog`):

```sh
pre-commit install --hook-type pre-commit --hook-type pre-push
```

If TruffleHog flags a value you have confirmed is not a secret, mark that line with a `# trufflehog:ignore` comment. If it flags something you did not add, report it to the repo owner (`sre-enablement`) and do not ignore it.
