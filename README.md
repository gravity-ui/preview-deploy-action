# preview-deploy-action

A GitHub action that deploys Storybook's static files to S3.
It's the second action of sequence "Build -> Deploy".
The Storybook link is added to the PR description footer with [pr-footer-action](https://github.com/gravity-ui/pr-footer-action).

## Inputs

- `project` (required) - ID of your project.
- `github-token` (required) - Token of a GitHub user or app which maintains the Storybook link in the PR description footer, usually a bot.
- `s3-key-id` (required) - Key ID for uploading to S3.
- `s3-secret-key` (required) - Secret key for uploading to S3.

## Example

```yaml
name: Preview Deploy

on:
  workflow_run:
    workflows: ['Preview Build']
    types:
    - completed

jobs:
  deploy:
    name: Deploy
    if: >
      github.event.workflow_run.event == 'pull_request' &&
      github.event.workflow_run.conclusion == 'success'
    runs-on: ubuntu-latest
    steps:
    - uses: gravity-ui/preview-deploy-action@v4
      with:
        project: uikit
        github-token: ${{ secrets.YC_UI_BOT_GITHUB_TOKEN }}
        s3-key-id: ${{ secrets.STORYBOOK_S3_KEY_ID }}
        s3-secret-key: ${{ secrets.STORYBOOK_S3_SECRET_KEY }}
```
