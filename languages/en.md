# Telegram Group verification bot · User guide

[简体中文](../README.md) · **English** · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Manage group permissions, keywords, greetings, shared presets and session opening and closing on Telegram and the web. Access depends on the owner and administrator permissions.

[Product page](https://krgbot.com/intl/en/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_en) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [All bots](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.en.md)

## Features

- Set exact or partial keyword matching, multiple replies, eligible roles and activation status.
- Configure up to five welcome messages with separate content, media, buttons and deletion delays.
- Save keyword and welcome presets and link groups for live updates.
- Configure text and images for opening and closing sessions separately. Save, preview and run group actions manually.
- Check group details and bot permissions, pin messages, create or renew invitation links and reload information.
- The owner manages administrator IDs and the global start message. Administrators manage only their assigned groups.

## User guide

### 1. Daily operations

Enter the mother bot through the Groupguard creation entry, clone as prompted and sign in with the Groupguard management key. Add your own bot to the group with the required administrator permissions. Group ownership is verified against the actual Telegram owner. The owner grants or revokes administrator access by Telegram UID and manages links between web accounts and actual UIDs. Authorized administrators manage only assigned groups and cannot add administrators or alter global startup. Select a group and check bot rights. Checking only refreshes verification; removal detaches this instance’s group configuration.

### 2. Messages and settings

Exact keywords match the entire message; fuzzy keywords match contained text. Select the trigger identity for administrator replies. Test in one group before saving a multi-group preset. Each keyword supports separate replies with exact/fuzzy matching, everyone/admin triggers, enabled state, text, buttons and media. Up to five welcome messages have individual cleanup seconds; 0 retains them. Groups can bind live to saved presets. Edits affect all bound groups. Deleting a preset keeps the binding name but disables its keywords and welcome; recreating that name reactivates them. Check scope and confirm clear and bulk-exact actions. Configure class start/end text, images and buttons separately. Save, preview and confirm before manual execution; existing independent mutes remain. Upload images (10 MiB), animations, video, documents, audio or voice (50 MiB), with 100 MiB per instance. Preview after upload; bot ID links automatically. Reuse this instance’s saved media if needed. Add http, https, tg or original callback buttons by row; same-row buttons sit together. Advanced editing preserves raw two-dimensional JSON. Original rules retain configuration but do not render JSON buttons on startup or class paths. Ordinary emoji are supported; premium custom Emoji are not.

### 3. Review and permissions

Check instance, target group and permissions before operating. Pins, invitations and group rights each require their Telegram permissions; saved configuration or bindings do not prove current permissions. If a group is missing, check bot membership and actual-owner verification, then recheck. Pins need a real message ID in that group. Generate temporary invitations, update invitations or reload. Queued operations still require Telegram delivery results. Reset affects only the current instance’s Groupguard settings and requires the specified confirmation text; other instances and platform accounts remain. Failures retain drafts; reload and review version conflicts before saving.

## FAQ

### Who can manage groups?

The owner manages the global start message, administrator access and links between web accounts and real Telegram user IDs. Administrators manage only their assigned groups.

### Can keywords and greetings include media?

Upload or reuse media from this instance. Save and preview it. Button support varies. Start messages and session opening and closing messages do not display JSON buttons.

### Which groups are affected by changes to a preset?

Check all linked groups before editing because changes apply immediately. Deleting a preset leaves its name linked. Recreating it with the same name activates it again.

### Why did pinning or creating an invitation link fail?

Check that the bot is still in the group and has the required administrator permissions. The message ID must belong to the target group. Saving settings cannot grant Telegram permissions.
