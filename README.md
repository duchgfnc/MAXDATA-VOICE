# MAXDATA 锁车音效库 · 分类版

车机 App「锁车音效 / 车外喊话」的在线音频仓库。**锁车音效 852 条，按 8 个类别分目录**，另含车外喊话 88 条。App 联网后拉 `manifest.json`，按需下载到本地播放，新增音效不用重发 APK。

> 版本 **v8** ｜ 锁车 **852** 条 ｜ 喊话 **88** 条 ｜ 锁车体积 **86.2 MB** ｜ 清单 `manifest.json` / `manifest-v8.json`
>
> 全部音频统一转码为 **16 kHz / 单声道 / PCM s16 WAV**（车机 `PcmPlayer` 直推 AudioTrack，不经过解码器）。

## 按类别找音效

| 类别 | 数量 | 目录 |
|---|---:|---|
| **网络热梗** | 596 | [`lock/meme/`](lock/meme/) |
| **动物自然** | 54 | [`lock/animal/`](lock/animal/) |
| **动漫影视** | 46 | [`lock/anime/`](lock/anime/) |
| **游戏音效** | 41 | [`lock/game/`](lock/game/) |
| **系统数码** | 39 | [`lock/system/`](lock/system/) |
| **AI语音** | 31 | [`lock/ai/`](lock/ai/) |
| **机械车辆** | 24 | [`lock/machine/`](lock/machine/) |
| **影视梗** | 21 | [`lock/tv/`](lock/tv/) |
| 车外喊话 | 88 | [`talk/`](talk/) |

## 清单字段

```json
{"id":"v8_lock_0001","cat":"lock","category":"网络热梗","label":"蜡笔小新 呱呱呱",
 "file":"lock/meme/v8_lock_0001.wav","sha256":"…","size":123456,"free":true,"ms":3860}
```

App 端（`OnlineVoice`）下载后按 `sha256` 与 `size` 双校验才落盘；`ms` 为时长，列表里显示。
版本号只接受**严格递增**，升级清单时同时更新 `manifest.json` 与 `manifest-v<N>.json`（后者走新路径，不受 CDN 缓存影响）。

## 试听

直接打开 [`index.html`](index.html)（数据内联，可离线；音频走 jsDelivr）。

## 来源与授权

音效来自公开音效站的整理合集（用户提供的「锁车音效大全」852 条），仅用于车机语音提示播放，不含音乐/影视正片片段。若有权利人异议，删除对应文件并下调清单版本即可。
