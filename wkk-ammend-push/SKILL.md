---
name: wkk-ammend-push
description: 本地二次修改补提交流程，适配 Gerrit 工作流：`git add .` → `commit amend` → `pull rebase` → 冲突检测 ⚔️ → 人工确认 ✅ → 推送远端
user-invocable: true
---


## Usage
/wkk-ammend-push

## Steps
1. 📥 执行：`git add .` 暂存全部本地修改
2. ✏️ 执行：`git commit --amend --no-edit` 复用原有提交信息补修改
3. 🔄 执行：`git pull --rebase origin master` 变基同步远端主干代码
4. ⚔️ 自动检测变基冲突：
   - 存在冲突：终止后续流程，列出冲突文件，输出标准解决指引
   - 无冲突：进入下一步推送确认
5. 🛡️ 二次弹窗确认：「✅ 已完成 Amend + Rebase 且无冲突，是否确认推送到 Gerrit refs/for/master？」
6. ✅ 用户同意后，执行：`git push origin HEAD:refs/for/master`

## Conflict Handling ⚠️
变基冲突触发时：
- 立即阻断所有后续操作，禁止强制推送
- 展示冲突文件列表
- 给到标准处理步骤：
  1. 手动修复文件冲突代码
  2. 修复完成执行：`git add .`
  3. 继续变基流程：`git rebase --continue`
  4. 如需放弃本次变基：`git rebase --abort`

## Confirmation
🛑 推送远端前 **强制人工二次确认**，防止误提交

## Output
📌 实时打印每一条 Git 命令执行日志
✅ 正常流程绿色成功提示
❌ 报错/冲突红色告警提示
