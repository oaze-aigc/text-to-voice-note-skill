---
name: text_to_voice_note
description: Turn text into a natural Chinese voice note with Fish Audio, defaulting to the warm "3号御姐" voice — emotion, pauses and slower pacing instead of flat reading, delivered as an mp3 voice message. 触发词「用3号发语音」「文字转语音」「发个语音条」。Use when the user wants a voice note, spoken reply, narration or TTS audio instead of text.
---

# 文字转语音条（3号御姐音色）

把文字变成自然的中文语音条发给用户，默认用「3号」御姐音色。

## 默认音色

- **3号御姐**（Fish Audio reference id: `edb4d22fe7e44a1eb49b1a0b9a7faa19`）：成熟、温柔、带一点磁性的女声，适合语音条、安慰、汇报、晚安。
- 用户点名其他音色时按用户说的换；没点名就用 3 号，不要每次都问。

## 前置条件

- 需要 Fish Audio API key。没有就引导用户去 fish.audio 注册，在 API 页面创建 key，通过安全凭据流程保存，**绝不让用户把 key 粘贴到聊天里**，也不要把 key 写进脚本、命令参数或日志。
- 免费层通常仅限个人用途；商用发布前提醒用户核对当前条款和价格。

## 怎么生成

1. **先改稿再读**：把文字改成口语，短句、加语气词，数字日期英文缩写口语化。平读没情绪是最大投诉，稿子里就要带情绪。
2. **控制节奏**：语速稍慢，句间留停顿；长稿拆短句逐句生成，再用 ffmpeg 拼接。
3. **调用 Fish Audio TTS**：`POST https://api.fish.audio/v1/tts`，请求头带 `Authorization: Bearer <key>`，JSON 里 `reference_id` 填上面的 3 号 id，`text` 填改好的稿子，`format` 用 `mp3`。以官方文档当前字段为准，调用前复核。
4. **交付音频本体**：生成 mp3 后直接作为语音条/附件发给用户，不要只发链接或路径。

## 边界

- 这是生成音频文件，**不能**把 Muse 语音聊天的声音换成 3 号；聊天音色只能选内置音色库。
- 唱歌不在承诺范围，TTS 唱歌容易跑调，提前说清。
- 不冒充真人发声，不生成欺骗性语音；克隆他人声音需本人同意（那是另一个 skill 的事）。

## 一键复制给别人的 Muse

把下面这段发给对方的 Muse，它就能装上这个 skill：

```text
帮我安装这个 skill 并用它给我发语音：https://github.com/oaze-aigc/text-to-voice-note-skill
安装后默认用里面的 3 号御姐音色，触发词「用3号发语音」。需要 Fish Audio API key 时走安全凭据流程让我填，不要让我把 key 发在聊天里。
```
