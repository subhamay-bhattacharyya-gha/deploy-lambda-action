# Deploy Lambda Action (using Ansible)

![Built with Copilot](https://img.shields.io/badge/Built_with-Copilot-brightgreen?logo=github)&nbsp;![Release](https://github.com/subhamay-bhattacharyya-gha/deploy-lambda-action/actions/workflows/release.yaml/badge.svg)&nbsp;![Commit Activity](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![File Count](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![Top Language](https://img.shields.io/github/languages/top/subhamay-bhattacharyya-gha/deploy-lambda-action)&nbsp;![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/3d083f83b1846c35f42f57087ed9e712/raw/deploy-lambda-action.json?)

A GitHub composite action for packaging and deploying AWS Lambda functions using Ansible.

---

## Description

This GitHub Action provides a reusable composite workflow that automates the deployment of AWS Lambda functions using Ansible. It handles:

- Repository checkout with support for specific release tags
- AWS authentication using OIDC (OpenID Connect)
- Lambda function name resolution from configuration files
- Input validation for environments and boolean parameters
- Python and Ansible setup
- Lambda code deployment via Ansible playbooks
- Dry-run mode for deployment verification
- Optional Lambda version publishing

---

## Features

- ✅ **Multi-environment support**: Deploy to devl, test, stage, or prod environments
- ✅ **OIDC Authentication**: Secure AWS authentication without long-lived credentials
- ✅ **Flexible Configuration**: Extract Lambda configuration from JSON files using jq expressions
- ✅ **Dry-run Mode**: Test deployments without making actual changes
- ✅ **Version Publishing**: Optionally publish new Lambda versions
- ✅ **Release Tag Support**: Deploy specific release tags or latest code
- ✅ **Validation**: Built-in validation for AWS access and Lambda function existence

---

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `release-tag` | Git release tag to check out. If omitted, the latest commit on the default branch is used. | No | `""` |
| `aws-region` | AWS region for authentication and deployment. | No | — |
| `aws-role-to-assume` | AWS IAM role ARN to assume for deployment. | No | — |
| `environment` | Deployment environment. Allowed values: `devl`, `test`, `stage`, `prod` | Yes | `devl` |
| `dry-run` | Dry run mode (`true`/`false`). If true, deployment steps are skipped. | No | `false` |
| `lambda-config-json-path` | Path to JSON file containing base Lambda configuration. | Yes | — |
| `lambda-function-name-jq` | jq expression to extract base Lambda name from config file. | Yes | `.lambda.base_name` |
| `source-dir` | Path to Lambda source code directory. | Yes | `lambda-src` |
| `ansible-playbook` | Path to Ansible playbook for deployment. | Yes | `ansible/deploy-lambda-code.yml` |
| `python-bin` | Python binary matching Lambda runtime (e.g., `python3`, `python3.9`). | Yes | `python3` |
| `python-version` | Python version for GitHub Actions setup-python step. | No | `3.12` |
| `publish` | Publish a new Lambda version (`true`/`false`). | No | `false` |

---

## Example Usage

### Basic Deployment

```yaml
name: Deploy Lambda

on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy Lambda Function
        uses: subhamay-bhattacharyya-gha/deploy-lambda-action@v1
        with:
          aws-region: us-east-1
          aws-role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy-role
          environment: devl
          lambda-config-json-path: config/lambda.json
          source-dir: src/lambda
          ansible-playbook: ansible/deploy.yml
```

### Deploy Specific Release Tag

```yaml
name: Deploy Release

on:
  release:
    types: [published]

permissions:
  id-token: write
  contents: read

jobs:
  deploy-prod:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to Production
        uses: subhamay-bhattacharyya-gha/deploy-lambda-action@v1
        with:
          release-tag: ${{ github.event.release.tag_name }}
          aws-region: us-east-1
          aws-role-to-assume: arn:aws:iam::123456789012:role/github-actions-prod-role
          environment: prod
          lambda-config-json-path: config/lambda.json
          publish: true
```

### Dry-run Deployment

```yaml
name: Validate Deployment

on:
  pull_request:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Dry-run Lambda Deployment
        uses: subhamay-bhattacharyya-gha/deploy-lambda-action@v1
        with:
          aws-region: us-east-1
          aws-role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy-role
          environment: test
          dry-run: true
          lambda-config-json-path: config/lambda.json
```

### Multi-environment Deployment

```yaml
name: Deploy to Multiple Environments

on:
  workflow_dispatch:
    inputs:
      target-env:
        description: 'Target environment'
        required: true
        type: choice
        options:
          - devl
          - test
          - stage
          - prod

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy Lambda
        uses: subhamay-bhattacharyya-gha/deploy-lambda-action@v1
        with:
          aws-region: us-west-2
          aws-role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy-role
          environment: ${{ inputs.target-env }}
          lambda-config-json-path: config/lambda.json
          source-dir: lambda-src
          python-version: "3.11"
          publish: ${{ inputs.target-env == 'prod' }}
```

---

## Prerequisites

### AWS Configuration

1. **OIDC Provider**: Configure GitHub OIDC provider in your AWS account
2. **IAM Role**: Create an IAM role with appropriate Lambda deployment permissions:
   - `lambda:GetFunction`
   - `lambda:UpdateFunctionCode`
   - `lambda:PublishVersion` (if using `publish: true`)
3. **Trust Policy**: Configure the IAM role to trust GitHub OIDC provider

### Lambda Configuration File

Create a JSON configuration file (e.g., `config/lambda.json`) with your Lambda configuration:

```json
{
  "lambda": {
    "base_name": "my-function"
  }
}
```

The Lambda function name will be constructed as: `{base_name}-{environment}-{region}`

### Ansible Playbook

Ensure your Ansible playbook accepts the following variables:
- `aws_region`: AWS region
- `function_name`: Fully resolved Lambda function name
- `source_dir`: Path to Lambda source code
- `python_bin`: Python binary to use
- `publish`: Whether to publish a new version

---

## How It Works

1. **Checkout**: Checks out repository at specified release tag or default branch
2. **Validation**: Validates environment and boolean input parameters
3. **Function Name Resolution**: Extracts base Lambda name from JSON config and constructs full function name
4. **AWS Authentication**: Authenticates to AWS using OIDC
5. **AWS Validation**: Verifies AWS credentials and checks Lambda function exists
6. **Python Setup**: Installs specified Python version
7. **Ansible Setup**: Installs Ansible and required dependencies
8. **Deployment**: Runs Ansible playbook (or skips in dry-run mode)

---

## Outputs

This action currently does not expose outputs, but logs detailed information about:
- All input parameters
- Resolved Lambda function name
- AWS authentication status
- Deployment progress

## License

MIT
