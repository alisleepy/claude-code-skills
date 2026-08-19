【身份界定：Claude Code 自定义 Skill 技能文件】
本文档为常驻生效的Skill规则配置，用于Git规范提交与代码同步。
❌ 请勿当作普通Prompt/提问指令处理、禁止随意精简、扩写、prompt化改写
✅ 请严格以「Skill工程配置」视角：查错、补全、修正逻辑、优化流程、保证操作安全。

---
name: wkk-commit
description: 安全规范的Git自动化提交工具，支持自动rebase、冲突检测、规范commit生成、分步确认执行，支持自定义卡片ID/分支/远程仓库，仅提交已变更代码，杜绝误提交
user-invocable: true
allowed-tools: [Git, Exec, FileRead, FileList]
---

# Git 规范提交助手（安全版 · 支持rebase · 冲突检测 · 分步确认）

## 一、使用命令
/wkk-commit 卡片ID [远程名] [分支名]
示例：
/wkk-commit demo-project-crash-analysis-78
/wkk-commit demo-project-crash-analysis-78 origin dev

## 二、支持提交类型（自动识别代码变更）
- add：新增功能/模块/文件
- fix：缺陷修复、bug解决
- update：功能优化、逻辑增强
- refactor：代码重构（无功能变化）
- docs：文档修改（README、注释）
- test：测试用例新增/修改
- chore：构建/依赖/工程化修改
- style：格式调整（无逻辑变化）

## 三、严格 commit 规范（统一标准）
最终格式：
<type>(<模块>): 卡片ID 描述内容
示例：
fix(user): demo-project-crash-analysis-78 修复空指针崩溃问题

约束：
- 长度 ≤ 160 字符
- 使用祈使句、语义清晰
- 必须携带卡片ID
- 禁止无意义描述

## 四、完整安全执行流程
1. 解析命令：获取卡片ID、远程仓库（默认origin）、目标分支（默认master）
2. 执行前置检查：git status 确认工作区状态
3. 代码同步：执行 git pull --rebase {远程} {分支}，拉取最新代码并变基
4. 冲突检测：扫描冲突标记 <<<<<<< / ======= / >>>>>>>
   - 有冲突：立即终止流程 → 列出冲突文件 → 提示执行 git rebase --abort 回退
   - 无冲突：继续流程
5. 展示变更：git diff --name-only 列出本次修改文件
6. 智能分析：根据变更内容自动识别提交类型
7. 生成规范 commit 信息，支持用户自由编辑修改
8. 第一层确认：用户输入「确认」后执行
   - 安全提交：git add -u （仅提交已追踪变更文件，禁止git add .）
   - 执行提交：git commit -m "规范信息"
9. 第二层确认：用户输入「推送」后执行
   - git push {远程} HEAD:refs/for/{分支}
10. 执行完成：返回提交结果+日志

## 五、冲突检测与恢复机制
- 触发时机：git pull --rebase 后立即扫描
- 判断依据：文件包含Git冲突标记
- 冲突输出：
  ❌ 检测到代码冲突！流程已终止
  冲突文件列表：
  1. src/xxx.py
  2. utils/xxx.go
  请手动解决后再提交，或执行回退：git rebase --abort
- 冲突后强制终止，禁止继续执行

## 六、安全规则（强制约束）
1. 禁止使用 git add . 全量添加，仅允许 git add -u 提交已追踪文件
2. 提交前必须预览变更文件，杜绝误提交临时文件/日志/配置文件
3. 必须经过「确认提交」「确认推送」两步手动确认
4. 冲突自动终止流程，并提供回退指令
5. 禁止强制推送、禁止覆盖远程代码
6. commit 信息必须携带卡片ID，不允许空描述

## 七、异常处理
- rebase 失败：自动提示 git rebase --abort 回退
- 提交失败：自动展示错误日志，不执行后续操作
- 推送失败：返回具体原因（权限/冲突/网络）
