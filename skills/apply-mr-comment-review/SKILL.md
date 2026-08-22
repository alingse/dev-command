---
name: apply-mr-comment-review
description: Review and apply PR/MR comments from code review platforms
---

# Apply PR/MR Comment Review

Read and analyze pull request (GitHub) or merge request (GitLab) comments, then apply valid suggestions to the code.

自动检测代码托管平台（GitHub 或 GitLab）并使用相应的 CLI 工具获取审查评论。

## Execution Steps

### 0. 平台检测（第一步）
执行以下命令检测当前仓库所属平台：

```bash
# 获取 remote URL
REMOTE_URL=$(git remote get-url origin)

# 检测 GitHub
if echo "$REMOTE_URL" | grep -qi "github"; then
    PLATFORM="github"
# 检测 GitLab
elif echo "$REMOTE_URL" | grep -qi "gitlab"; then
    PLATFORM="gitlab"
fi
```

### 1. Identify Current Branch Context
- Get current branch name: `git branch --show-current`
- Find the associated PR/MR for current branch

**GitHub**:
```bash
# 查找当前分支的 PR
gh pr view --json number,title,state,url
```

**GitLab**:
```bash
# 查找当前分支的 MR
glab mr view --json iid,title,state,webUrl
```

### 2. Fetch Review Comments

**GitHub**:
```bash
# 获取 PR review comments
gh pr view <pr-number> --json comments,body \
  | jq '.comments[] | select(.author.type == "User")'
```

**GitLab**:
```bash
# 获取 MR discussions/notes
glab api "/projects/:fullpath/merge_requests/<mr-iid>/notes" \
  | jq '.[] | select(.type == null)'  # 排除系统消息
```

**优先级**：人工评审员评论 > 机器人评论

### 3. Analyze Comment Validity
- Check if comment is still relevant to current code
- Verify suggested changes are appropriate
- Consider context and potential side effects
- Identify comments that should be applied vs. discussed

### 4. Apply Valid Changes
- For each valid comment, make the suggested code change
- Ensure changes preserve code functionality
- Follow project code style and conventions

### 5. Summary Report
- List all comments processed
- Indicate which changes were applied
- Explain why any comments were skipped
- Notify user of completion

### 6. Important Constraints
- Do NOT commit or push changes
- Let user review before committing

## Usage

```
/apply-mr-comment-review
```

## Requirements

- Git repository
- **GitHub**: GitHub CLI (`gh`) installed and authenticated
- **GitLab**: GitLab CLI (`glab`) installed and authenticated

## Platform Detection Reference

```bash
# 检测平台脚本
detect_platform() {
    local remote_url=$(git remote get-url origin 2>/dev/null)
    if [ -z "$remote_url" ]; then
        echo "error: No git remote found"
        return 1
    fi

    if echo "$remote_url" | grep -qi "github\.com"; then
        echo "github"
    elif echo "$remote_url" | grep -qi "gitlab\.(com|com\.cn)"; then
        echo "gitlab"
    else
        echo "error: Unsupported platform: $remote_url"
        return 1
    fi
}

# 使用
PLATFORM=$(detect_platform)
echo "Detected platform: $PLATFORM"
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

## Example Output

```
## Review Summary

Detected platform: GitHub

### Comments Applied (3)
- Fix variable naming typo on line 42 ✓
- Add error handling for API call ✓
- Update deprecated method call ✓

### Comments Skipped (2)
- Suggests major refactor (requires discussion)
- Bot comment: format code (low priority)

### Files Modified
- src/api/service.ts
- src/utils/helpers.ts

Changes are ready for your review. Commit when ready.
```

## Platform-Specific Notes

**GitHub**:
- Comments include both review comments and regular comments
- Use `gh pr view --json comments` to fetch
- Line numbers are relative to the diff

**GitLab**:
- Comments are called "discussions" and "notes"
- Use `glab mr view` or direct API calls
- May need to handle threaded discussions differently
