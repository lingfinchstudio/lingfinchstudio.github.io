---
title: 凌风飞行 / Lingfinch Flight Academy – 隐私说明 / Privacy Policy (Lingfinch Studio)
permalink: /drone-flight-simulator/privacy/
---

# 隐私说明

本说明介绍《凌风飞行学院》（Lingfinch Flight Academy）会在你的电脑上保存哪些数据、哪些功能会联网，以及怎样删除这些数据。

## 简要结论

- 全部课程、挑战和自由飞行都可以离线游玩，不需要任何账号。
- 游戏不收集你的姓名、邮箱或联系方式，不含广告，也不做广告追踪。
- AI 复盘和 AI 问答默认关闭。只有你自己配置了 Azure OpenAI 服务并在设置中打开 AI 后，游戏才会把相关内容发送给 Microsoft。
- 语音识别、教官语音和地图导入都在本机完成，不联网。

## Microsoft Store 版

从 Microsoft Store 安装的版本不包含 AI 复盘、AI 问答和 Microsoft 账户登录，即使数据目录里有 `ai.json` 也不会启用。游戏本身不上传任何数据，唯一会联网的是下文所述 Unity 引擎可能发送的匿名硬件统计。离线教官问答、教官语音和语音识别照常可用。

商店版和其他版本把数据保存在同一个数据目录里（见下文），所以重新安装后进度还在。卸载商店版不会删除这个目录。

## 保存在本机的数据

Windows 版的所有用户数据都放在同一个数据目录里：

`%USERPROFILE%\AppData\LocalLow\Drone Flight Simulator\Drone Flight Trainer`

游戏的"关于"页面会显示这个目录的实际路径。目录里主要有：

- **设置**：画面、声音、语言、按键绑定和手柄校准。
- **玩家档案**：`profiles` 文件夹，每个档案一份，保存学院进度、每日练习计划和个人偏好。档案名称由你自己输入，只保存在本机。
- **个人最好成绩轨迹**：`ghosts` 文件夹，用于影子比赛。
- **你的地图**：`Maps` 文件夹，你放进去或用"打开文件…"导入的地图都在这里。
- **录像**：`videos` 文件夹。录像的声音来自游戏本身，不录麦克风。
- **语音缓存**：`speech-cache` 文件夹，存放本机语音合成生成的教官语音。
- **日志**：`logs` 文件夹中的崩溃日志，以及 Unity 引擎的运行日志。崩溃日志只记录产品名、版本号、引擎版本和操作系统版本，以及出错信息，不会被自动上传。
- **AI 相关（只在使用 AI 时出现）**：你填写的服务地址、每天的请求次数（用于每日上限），以及 Microsoft 账户登录凭据（按当前 Windows 用户加密保存）。
- **其他**：首次启动和麦克风使用同意的记录。

使用按键说话时，麦克风录音只在你按住按键期间进行，录音存成临时文件交给 Windows 本机的语音识别，识别结束后立即删除。

网页试玩版把存档保存在浏览器的网站存储中，不会写到电脑的其他位置。

## 怎样删除这些数据

- **安装版**：卸载时安装程序会询问是否同时删除用户数据（上面的数据目录，以及旧版本放在安装目录中的 `maps` 文件夹）。默认选"否"，即保留数据；选"是"会一起删除。
- **压缩包版**：删除游戏文件夹，并手动删除上面的数据目录。
- **商店版**：在 Windows 设置中卸载游戏，并手动删除上面的数据目录。
- **网页版**：在浏览器中清除该网站的数据。
- **只想退出 Microsoft 账户**：在设置中选择"退出登录"，本机保存的登录凭据会被移除。

## 会联网的功能

### AI 复盘与 AI 问答（默认关闭）

AI 功能需要同时满足两个条件才会联网：你在数据目录的 `ai.json` 或环境变量中配置了自己的 Azure OpenAI 服务地址，并且在设置中打开了 AI。游戏本身不附带任何服务地址。网页版不提供 AI。

打开后，数据会发送到你配置的 Microsoft Azure OpenAI 服务，由 Microsoft 按其隐私条款处理：

- **飞行复盘**只发送一份经过筛选的飞行摘要，例如课程、飞行模式、用时、星级、得分、是否坠机、风速和分段统计等数值，不包含档案名称、文件路径或其他标识信息。
- **问答**会发送你输入或说出的问题文字，以及回答问题所需的上下文：当前所在的画面、学院进度和最近一次飞行的摘要。

### Microsoft 账户登录（可选）

使用 AI 时可以在游戏内用 Microsoft 账户登录。登录时，你在浏览器中输入 Microsoft 提供的代码，游戏不会接触你的密码。游戏会在本机加密保存登录凭据，并在设置中显示账户名，但不会把它发送给 Microsoft 以外的任何人。

### 网页试玩版的下载

网页版会从托管它的网站下载游戏文件、地图和当前语言的教官语音包。这和打开任何网页一样，托管网站可以看到普通的访问记录。

### Unity 引擎

游戏使用 Unity 引擎制作。游戏关闭了 Unity 的云分析和云端崩溃上报，但 Unity 引擎可能会向 Unity Technologies 发送匿名的硬件与引擎统计信息（例如显卡型号、操作系统版本），由 Unity 按其隐私政策处理：https://unity.com/legal/privacy-policy

### 不联网的功能

- **地图导入**：游戏读取你放进地图文件夹的地图文件，不会去网上下载地图。
- **语音识别**：使用 Windows 自带的离线语音识别。
- **教官语音**：使用预先录制的语音或 Windows 本机语音合成。

---

# Privacy (English)

This note explains what Lingfinch Flight Academy stores on your computer, which features go online, and how to delete your data.

## In short

- Every lesson, challenge and free flight works offline, with no account.
- The game does not collect your name, email address or contact details. It has no ads and no ad tracking.
- AI review and AI questions are off by default. The game sends anything to Microsoft only after you configure your own Azure OpenAI service and switch AI on in Settings.
- Speech recognition, the coach voice and map import all run on your computer and do not go online.

## Microsoft Store version

The version installed from the Microsoft Store has no AI review, no AI questions and no Microsoft account sign-in, and it ignores `ai.json` even if the file exists. The game itself uploads nothing; the only thing that may go online is the anonymous hardware statistics the Unity engine sends, described below. The offline coach answers, the coach voice and speech recognition work as usual.

The Store version keeps its data in the same data folder as the other versions (see below), so your progress is still there after you reinstall. Uninstalling the Store version does not delete that folder.

## Data stored on your computer

The Windows version keeps all user data in one folder:

`%USERPROFILE%\AppData\LocalLow\Drone Flight Simulator\Drone Flight Trainer`

The About page in the game shows the actual path. The folder contains:

- **Settings**: graphics, sound, language, key bindings and controller calibration.
- **Player profiles**: the `profiles` folder, one entry per profile, with academy progress, daily practice plans and personal preferences. You type the profile names yourself, and they stay on this computer.
- **Personal-best tracks**: the `ghosts` folder, used for ghost races.
- **Your maps**: the `Maps` folder, holding the maps you put there or open with "Open file…".
- **Videos**: the `videos` folder. The sound in a video is the game's own audio; the microphone is not recorded.
- **Speech cache**: the `speech-cache` folder, holding coach lines produced by the local text-to-speech.
- **Logs**: crash logs in the `logs` folder, plus the Unity engine log. A crash log records the product name, the game, engine and operating system versions, and the error itself. Crash logs are never uploaded.
- **AI files (only if you use AI)**: the service address you entered, daily request counts for the daily limit, and your Microsoft sign-in, encrypted for the current Windows user.
- **Other**: records of the first launch and of your microphone consent.

For push-to-talk, the microphone records only while you hold the key. The recording is saved as a temporary file, passed to the offline Windows speech recognizer, and deleted as soon as recognition finishes.

The web demo keeps its saves in the browser's site storage and writes nothing elsewhere on your computer.

## Deleting your data

- **Installed version**: when you uninstall, the uninstaller asks whether to delete your user data (the folder above, and the `maps` folder that earlier versions kept in the install folder). The default is No, which keeps the data.
- **Zip version**: delete the game folder, then delete the data folder above by hand.
- **Store version**: uninstall the game in Windows Settings, then delete the data folder above by hand.
- **Web demo**: clear this site's data in your browser.
- **To sign out of your Microsoft account only**: choose Sign out in Settings. The saved sign-in is removed from this computer.

## Features that go online

### AI review and AI questions (off by default)

AI goes online only when both of these are true: you have entered your own Azure OpenAI service address in `ai.json` in the data folder or in environment variables, and you have switched AI on in Settings. The game does not ship with any service address. The web demo has no AI.

When AI is on, data goes to the Microsoft Azure OpenAI service you configured, and Microsoft handles it under its privacy terms:

- **Flight review** sends only a filtered flight summary of values such as the lesson, flight mode, time, stars, score, whether you crashed, the wind and per-segment statistics. It contains no profile names, file paths or other identifying details.
- **Questions** send the text you typed or spoke, along with the context needed to answer: the current screen, your academy progress and a summary of your last flight.

### Microsoft account sign-in (optional)

To use AI you can sign in with a Microsoft account inside the game. You sign in by entering a code from Microsoft in your browser, and the game never sees your password. The game stores the sign-in encrypted on your computer and shows the account name in Settings. It does not send it to anyone other than Microsoft.

### Web demo downloads

The web demo downloads the game files, maps and the coach voice pack for your language from the site that hosts it. As with any web page, the host can see ordinary access logs.

### The Unity engine

The game is built with the Unity engine. Unity's cloud analytics and cloud crash reporting are switched off, but the engine may send anonymous hardware and engine statistics (such as your graphics card model and operating system version) to Unity Technologies, which handles them under its privacy policy: https://unity.com/legal/privacy-policy

### Features that stay offline

- **Map import**: the game reads map files you place in the map folder and does not download maps from the internet.
- **Speech recognition**: uses the offline speech recognizer built into Windows.
- **Coach voice**: uses pre-recorded lines or the local Windows text-to-speech.
