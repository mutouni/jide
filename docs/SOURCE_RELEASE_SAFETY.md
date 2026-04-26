# 开源前安全清单

这个发布包适合先做 GitHub 下载页和 Release 分发。不要直接把当前开发仓库原样公开。

## 已检查

- 当前 APK：`downloads/jide-v0.1.0-internal.apk`
- 包名：`com.longxia.jide`
- 版本：`0.1.0`
- 已对 APK 快扫以下私密字段，结果未命中：
  - 桥接域名片段
  - 桥接 token 片段
  - 火山语音 appId / appKey / token 片段
  - `BRIDGE_TOKEN`
  - `volc.speech`

## 必须避免公开

当前 Android 开发仓库中存在本机私密配置文件，例如：

```text
local.properties
```

该文件包含 SDK 路径、语音服务配置、桥接地址和 token。公开源码前必须删除或改成示例文件。

## 推荐公开策略

第一阶段先公开：

- README
- 安装说明
- 隐私说明
- 宣传图
- GitHub Release APK

暂不公开：

- 原始开发仓库
- 本地日志
- `.codex-watch`
- `local.properties`
- 任何 token、key、私有服务地址
- 用户真实记忆、聊天记录、测试日志

## 源码公开前需要做

- 新建干净仓库，只放记得相关源码。
- 删除赤妖、Hermes、本尊、小妖、舞台剧等内部命名。
- 删除所有本地路径、真实服务地址、token 和测试账号。
- 提供 `.env.example` 或 `local.properties.example`。
- 检查 Git 历史，确认秘密没有出现在历史提交里。
- 使用正式签名包，不要用个人调试签名作为长期发布版本。

