---
name: weekly-work-summary
description: 生成本周工作总结（基于最近 7 天的合并请求/MR）
---

# 本周工作汇总

生成本周工作总结报告，基于最近 7 天内合并的代码请求。

自动检测代码托管平台（GitHub 或 GitLab）并使用相应的 CLI 工具。

## 使用方法

```
/weekly-work-summary
/weekly-work-summary <username>
```

**参数说明**：
- 无参数时：使用当前登录用户
- 指定用户名：生成指定用户的工作汇总

## 执行流程

### 0. 平台检测（第一步）
执行以下命令检测当前仓库所属平台：

```bash
# 检测 GitHub
git remote get-url origin | grep -E "github\.com"

# 检测 GitLab
git remote get-url origin | grep -E "gitlab\.com"
```

根据检测结果选择 CLI 工具：
- **GitHub**: 使用 `gh` CLI
- **GitLab**: 使用 `glab` CLI

### 1. 获取用户信息
- **无参数时**：从当前上下文获取用户信息
  - GitHub: `gh api user --jq '.login'`
  - GitLab: `glab api /user | jq -r '.username'`
- **指定用户名时**：查询用户 ID 和基本信息

### 2. 获取合并请求（MR/PR）数据

**GitHub**:
```bash
gh search prs --author <username> --merged \
  --query "merged:>=$(date -v-7d +%Y-%m-%d)" \
  --json title,number,state,mergedAt,closedAt,url,body
```

**GitLab**:
```bash
glab api "/merge_requests?author_username=<username>&state=merged" \
  | jq ".[] | select(.merged_at != null)
    | select(.merged_at >= \"$(date -v-7d -u +%Y-%m-%dT%H:%M:%SZ)\")"
```

获取详细信息：标题、状态、创建时间、合并时间、关联任务/需求

**重要**：严格过滤最近 7 天内的数据，确保周报只包含本周工作内容。

### 3. 二次时间过滤
- 只保留创建或合并时间在最近 7 天内的请求
- 排除本周之前的数据
- 确保数据准确性

### 4. 数据处理和去重
- 按关联任务/需求数量倒序排列
- **去重处理**：
  - 合并重复或相似的请求
  - 对于完全重复的内容（如相同版本的依赖更新），只保留一条
  - 对于相似内容，合并为一条总结性的进展说明

### 5. MR/PR 标题总结（重要）

**核心要求**：进展说明必须是对 MR/PR 标题的**总结**，而不是直接列举所有标题。

**处理步骤**：

1. **去重和合并**：
   - 识别并合并重复或相似的 MR（如相同的依赖更新、相同功能的不同实现）
   - 对于完全重复的内容，只保留一条
   - 对于相似内容，合并为一条总结

2. **总结原则**：
   - 将同一任务/需求下的多个**相关** MR 合并为精简的进展说明
   - 如果多个 MR 是**不相关**的，可以分别总结为多个进展说明
   - 去除 MR 标题中的技术细节前缀（如 `feat:`, `fix:`, `refactor:` 等）
   - 提取核心工作内容，用自然语言描述
   - 对于系列性工作，总结为一条说明而不是逐一列举

3. **总结示例**：
   - 多个迁移 MR → `完成 ticket、task_log 等模块从 BORM 到 GORM 的迁移`
   - 多个策略相关 MR → `实现策略自动处置功能，升级 Go 版本到 1.24`
   - 重复的依赖更新 → `更新项目依赖到 v0.10.66`

**禁止做法**：
- ❌ 直接列举所有 MR 标题
- ❌ 保留技术性前缀（如 `feat:`, `fix:`）
- ❌ 保留重复或相似的 MR 说明

### 6. 生成周报文件

**文件名格式**：`{username}-{date}-week.md`
- `username`: 用户名
- `date`: 本周最后一天日期，格式 `YYYY-MM-DD`
- 示例: `zhangsan-2026-01-08-week.md`

**文件内容格式**：

```markdown
### [任务名称](任务链接)

- 进展说明 1

- 进展说明 2

### [需求名称](需求链接)

 - 进展说明 1

 - 进展说明 2
```

**格式规则**：
1. **任务/需求格式**：`[名称](链接)` 的 markdown 链接格式
2. **链接格式**：使用实际任务管理系统的链接格式
3. **进展格式**：
   - 任务的进展：使用 `-` 开头（无前导空格）
   - 需求的进展：使用 ` -` 开头（有一个前导空格，与需求名称对齐）
4. **分组规则**：每个任务/需求及其进展归为一组，组之间空一行

**内容要求**：
- 文件内容仅包含用户本周工作总结，不包含任何其他说明或元信息
- 精简核心，只保留本周工作进展
- 每个任务/需求单独一行，进展换行显示
- **进展说明必须是对 MR 标题的总结**

**完整示例**：

```markdown
### [数据库迁移计划](https://github.com/org/repo/issues/123)

- 完成 ticket、task_log、historydata 等模块从 BORM 到 GORM 的迁移

### [用户举报自动处置](https://github.com/org/repo/issues/456)

 - 实现策略自动处置功能，引入统一处理结果结构体

 - 升级 Go 版本到 1.24

### [图片显示问题](https://github.com/org/repo/issues/789)

- 更新项目依赖到 v0.10.66

- GIF 格式图片显示时调整为原图不裁剪
```

## 依赖要求

- Git 仓库
- **GitHub**: GitHub CLI (`gh`) 已安装并认证
- **GitLab**: GitLab CLI (`glab`) 已安装并认证

## 配置说明

```bash
# GitHub - 安装 gh
# macOS: brew install gh
# 认证: gh auth login

# GitLab - 安装 glab
# macOS: brew install glab
# 认证: glab auth login
```

## 注意事项

1. **时间范围严格限制**：只处理最近 7 天内的数据
2. **平台自动检测**：根据 git remote URL 自动选择 CLI 工具
3. **进展必须总结**：不能直接列举 MR 标题，必须进行总结和去重
4. **文件保存位置**：保存到当前工作目录
5. **避免提交代码**：此命令只生成报告，不执行任何 git 操作

## 平台检测命令参考

```bash
# 获取 remote URL
git remote get-url origin

# 检测是否为 GitHub
git remote get-url origin | grep -qi "github"

# 检测是否为 GitLab
git remote get-url origin | grep -qi "gitlab"
```
