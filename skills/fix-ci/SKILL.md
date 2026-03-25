---
description: Diagnose and fix CI/CD build failures
---

# Fix CI Error

Diagnose and repair continuous integration build failures automatically.

自动检测 CI 平台（GitHub Actions、GitLab CI、Jenkins 等）并使用相应工具获取构建日志。

## Overview

This command analyzes CI/CD build logs, identifies the root cause of failures, and provides fixes for common issues.

## Execution Steps

### 1. 检测 CI 平台（第一步）
按优先级检测当前项目使用的 CI 平台：

```bash
# 1. 检测 GitHub Actions
[ -d ".github/workflows" ] && echo "GitHub Actions"

# 2. 检测 GitLab CI
[ -f ".gitlab-ci.yml" ] && echo "GitLab CI"

# 3. 检测 Jenkins
[ -f "Jenkinsfile" ] && echo "Jenkins"

# 4. 检测 Azure Pipelines
[ -f "azure-pipelines.yml" ] && echo "Azure Pipelines"

# 5. 检测 CircleCI
[ -d ".circleci" ] && echo "CircleCI"
```

### 2. 根据平台获取失败构建

**GitHub Actions**:
```bash
# 获取当前分支的最近失败 workflow run
gh run list --branch $(git branch --show-current) --limit 10 --json databaseId,status,conclusion,name,createdAt \
  | jq -r '.[] | select(.conclusion == "failure") | .databaseId' | head -1

# 获取失败日志
gh run view <run-id> --log-failed
```

**GitLab CI**:
```bash
# 获取当前项目失败的 pipeline
glab api "/projects/:fullpath/pipelines?status=failed&per_page=5" \
  | jq -r '.[0].id'

# 获取失败日志
glab api "/projects/:fullpath/jobs/<job-id>/trace"
```

**Jenkins**:
```bash
# 需要 Jenkins CLI 或 API 调用
# JENKINS_URL="https://jenkins.example.com"
# curl -s "$JENKINS_URL/job/<job-name>/lastFailedBuild/consoleText"
```

### 3. Identify Project Context
- Extract project name from directory structure
- Get current branch name and recent commits

### 4. Analyze Build Logs
- Parse build log output for error messages
- Identify failure stage (build, test, lint, deploy)
- Extract stack traces and error codes

### 5. Diagnose Root Cause
Categorize the failure type:

| Category | Common Causes |
|----------|---------------|
| **Build Errors** | Syntax errors, missing dependencies, version conflicts |
| **Test Failures** | Broken tests, flaky tests, environment issues |
| **Lint Errors** | Code style violations, unused imports |
| **Infrastructure** | Resource limits, network issues, timeouts |
| **Configuration** | Invalid settings, missing secrets, wrong environment |

### 6. Apply Fixes
Based on the diagnosis, implement appropriate fixes:

**Dependency Issues**:
- Update package manager files (`package.json`, `go.mod`, `requirements.txt`)
- Run dependency installation commands
- Pin specific versions if needed

**Build Errors**:
- Fix syntax errors
- Resolve import/require issues
- Update build configuration

**Test Failures**:
- Fix broken test logic
- Update test expectations
- Handle flaky tests with retries

**Lint Issues**:
- Run auto-formatting tools
- Fix style violations
- Update lint rules if needed

### 7. Verify and Report
- Display diagnosis summary
- List all changes made
- Provide instructions for re-running build
- Suggest manual review if needed

## Usage

```
/fix-ci
```

## Requirements

- Git repository with CI/CD configuration
- **GitHub Actions**: GitHub CLI (`gh`) installed and authenticated
- **GitLab CI**: GitLab CLI (`glab`) installed and authenticated
- **Jenkins**: Jenkins CLI or API access

## Supported CI Platforms

| Platform | Detection Method | CLI Tool |
|----------|-----------------|----------|
| **GitHub Actions** | `.github/workflows/` directory exists | `gh` |
| **GitLab CI** | `.gitlab-ci.yml` file exists | `glab` |
| **Jenkins** | `Jenkinsfile` exists | Jenkins CLI/API |
| **Azure Pipelines** | `azure-pipelines.yml` exists | Azure CLI |
| **CircleCI** | `.circleci/` directory exists | CircleCI CLI |

## Platform Detection Script

```bash
detect_ci_platform() {
    if [ -d ".github/workflows" ]; then
        echo "github"
    elif [ -f ".gitlab-ci.yml" ]; then
        echo "gitlab"
    elif [ -f "Jenkinsfile" ]; then
        echo "jenkins"
    elif [ -f "azure-pipelines.yml" ]; then
        echo "azure"
    elif [ -d ".circleci" ]; then
        echo "circleci"
    else
        echo "unknown"
    fi
}
```

## Example Output

```
## CI Failure Diagnosis

### Build Information
- Platform: GitHub Actions
- Workflow: ci.yml
- Branch: feature/new-auth
- Commit: a1b2c3d
- Status: Failed

### Root Cause
**Category**: Build Error
**Issue**: Missing dependency `@types/node` not found

### Fix Applied
Updated package.json:
+ "devDependencies": {
+   "@types/node": "^20.0.0"
+ }

Run `npm install` to install new dependencies.

### Next Steps
1. Review changes
2. Run tests locally: `npm test`
3. Commit and push to trigger new build
```

## CLI Installation

```bash
# GitHub CLI
brew install gh
gh auth login

# GitLab CLI
brew install glab
glab auth login
```
