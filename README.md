# Telegram 验群机器人 · 群资料核验、认证卡片与官方联系方式

**简体中文** · [English](languages/en.md) · [العربية](languages/ar.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [हिन्दी](languages/hi.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Português](languages/pt.md) · [Русский](languages/ru.md) · [ไทย](languages/th.md) · [Türkçe](languages/tr.md) · [Tiếng Việt](languages/vi.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md)

在 Telegram 与独立 Web 工作台管理群权限、关键词、欢迎消息、共享预设及上下课，按所有者和授权管理员范围操作。

[产品官网](https://krgbot.com/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_zh-CN) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [机器人总目录](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.md)

**如何识别同名群？** [在线查看核对群资料和认证卡片](https://krgbot.com/bots/groupguard/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_field_guide&utm_content=group-verification#certificate) · [下载速查手册，见第 7 页](https://github.com/mbotj/krgbot-telegram-bot-guides/releases/download/quickstart-zh-v1.0/KRG-BOT-Telegram-Quickstart-ZH.pdf)

## 群成员看到的资料和后台不一致

1. 先核对群 ID，群名相同也可能是两个不同的群。确认当前管理员获授权管理该群。
2. 分别检查登记的群名、验群图片、官方联系方式。若还要修改共享预设，先核对它关联的其他群。
3. 保存后让普通成员重新查看验群卡片并核对内容。若目标是让新人通过验证后再发言，请使用群管机器人。

## 如何检查群资料是否对应正确的群？

1. 选择一个测试群，记录群 ID、群名和准备展示的联系方式。
2. 在后台核对目标群与所用预设，再检查群资料、欢迎语和邀请链接指向的群。
3. 使用普通成员视角核对公开内容。若链接异常，先检查创建邀请链接的权限和实际投递结果。

[查看首次配置和排查步骤](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/guides/telegram-group-verification-bot.md)

## 验群机器人换群后要重新核对什么？

把旧群与新群分成两行，记录群 ID、展示名称、认证图片和官方联系方式。即使名称没有变化，也要检查成员从新群拿到的卡片是否对应新群。

[登记验群资料](https://krgbot.com/bots/groupguard/guide#certificate) · [换群后的验证步骤](https://krgbot.com/bots/groupguard/guide#guard-verify)

[复制验群机器人换群核验表](checklist.md)

## 功能介绍

- 关键词回复：精确或模糊匹配、多条回复、触发身份和启停设置。
- 入群欢迎：最多五条欢迎消息，分别设置内容、媒体、按钮与清理时间。
- 多群预设：保存并实时绑定关键词和欢迎配置，集中维护关联群。
- 上下课：分别配置文字与图片，保存、预览后手动执行群管理操作。
- 群权限与工具：检查群信息与机器人权限、置顶指定消息、生成或更新邀请链接及重新加载。
- 独立管理：所有者维护管理员 UID 与全局启动消息，授权管理员只操作其范围内的群。

## 操作指南

### 1. 日常业务操作

从验群创建入口进入母体，按提示克隆，以验群管理密钥登录。把自己的机器人加入群，授予所需管理员权限。群归属以 Telegram 真实群主信息验证。 所有者按 Telegram UID 添加或撤销管理员，并管理 Web 账号与真实 UID 的绑定。授权管理员仅管理授权群，不能添加管理员或改全局启动。选择群后检查机器人权限；检查仅刷新验证信息，移除解除当前实例的群配置。

### 2. 消息与设置

精确关键词匹配全文，模糊匹配包含该词的消息；管理员回复需选择触发身份。先在一个群测试再保存为多群预设。每个关键词有多条独立回复，可设置精确/模糊、所有人/管理员、启停、文字、按钮及媒体。欢迎最多五条，每条清理秒数独立，0 为保留。群可实时绑定已存预设；编辑影响全部绑定群。删除保留绑定名但停用其关键词与欢迎，同名重建再次生效。清空和批量精确操作须核对范围并确认。 上下课分别设置文字、图片及按钮；手动执行前保存，再预览确认，不覆盖原有独立禁言。网页支持图片（10 MiB）、动图、视频、文档、音频、语音（50 MiB），实例合计 100 MiB；上传后预览确认，机器人 ID 自动关联，也可复用本实例媒体。按钮按行添加 http、https、tg 或原版回调数据，同排并列；高级编辑保留原始二维 JSON。按原版规则，启动与上下课保留配置但不渲染 JSON 按钮。支持普通 emoji，不支持会员自定义 Emoji。

### 3. 核对与权限

操作前核对实例、目标群及权限。置顶、邀请链接、群权限修改需要各自 Telegram 权限；配置保存或绑定成功不代表当前权限有效。找不到群先核对机器人仍在群及真实群主验证，再重新检查。置顶填写该群真实消息 ID；可生成临时邀请、更新邀请或 reload。排队表示仍需等待 Telegram 投递，不能视作已成功。重置当前实例仅清理当前验群业务设置，需指定确认文字，不影响其他实例或平台账号。失败保留草稿；版本冲突先重读核对再保存。

## 常见问题

### 谁可以管理群？

所有者管理全局启动与管理员授权；授权管理员只管理自己授权范围内的群。Web 账号与真实 Telegram UID 的绑定由所有者管理。

### 关键词和欢迎可以带媒体吗？

可以上传或复用当前实例媒体，保存后先预览；各路径按钮渲染规则不同，启动与上下课不渲染 JSON 按钮。

### 预设修改会影响哪些群？

所有实时绑定该预设的群都会受到影响，请先核对绑定范围。删除预设不会清除绑定名，同名重建会再次生效。

### 为什么置顶或邀请链接失败？

检查机器人仍在群内且具备对应管理员权限；置顶消息 ID 必须属于目标群，保存配置不能代替 Telegram 权限。
