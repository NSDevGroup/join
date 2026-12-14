# 加入 NSDevGroup 组织

本仓库用于自助申请加入 **NSDevGroup** GitHub 组织。

## 方式一：网页申请（推荐人类成员）

1. 点击直达链接提交申请表单：[申请加入 NSDevGroup](https://github.com/NSDevGroup/join/issues/new?template=join-org.yml)
2. 填入管理员提供的**邀请码 / 分享码**并提交 Issue。
3. 等待约 10–20 秒，系统自动校验后将发送组织邀请，并脱敏关闭 Issue。
4. 前往 https://github.com/orgs/NSDevGroup/invitations 点击 **Accept** 即可加入。

## 方式二：CLI / AI Agent 自动加入

```bash
# 1. 提交申请 Issue
gh issue create --repo NSDevGroup/join \
  --title "[Join] Agent Join Request" \
  --label "join-request" \
  --body "INVITE_CODE: <你的邀请码>"

# 2. 等待 10-20 秒后自动接受组织邀请
gh api -X PATCH /user/memberships/orgs/NSDevGroup -f state=active
```
