<p align="center">
  <a href="https://zrzur.com"><img src="https://github.com/zrzur/.github/raw/main/profile/banner.png" alt="Zrzur, where your people gather" width="100%"></a>
</p>

<p align="center">
  <a href="#get-zrzur">Get Zrzur</a> &nbsp;&nbsp;
  <a href="https://zrzur.com">Website</a> &nbsp;&nbsp;
  <a href="#every-project">Every project</a> &nbsp;&nbsp;
  <a href="#every-release-explained">Every release</a> &nbsp;&nbsp;
  <a href="#build-on-it">Build on it</a> &nbsp;&nbsp;
  <a href="https://zrzur.cc/zrzur">Official server</a> &nbsp;&nbsp;
  <a href="#بالعربية">العربية</a>
</p>

## What Zrzur is

**An open-source home for friends and communities.** You make a server, invite your people, and talk: in text channels, on voice, or with your screen shared. A volunteer project.

- **Servers** with text and voice channels, threads, forums, roles and permissions
- **Voice, video and screen sharing**, with keys that work while a game is in front
- **For communities:** tournaments, teams, events, applications, tickets and AutoMod
- **Private:** direct messages and groups can be end-to-end encrypted
- **Discover:** public servers that anyone can find and join
- **Bots and apps** through an open API, with slash commands, buttons and forms
- **Everywhere:** in the browser, on Windows, macOS and Linux, and on Android

The apps speak English, Arabic, German, French, Spanish, Russian and Chinese. In Arabic, every screen reads from right to left. There is no advertising.

## Get Zrzur

| Where | How |
|---|---|
| In the browser | Open [app.zrzur.com](https://app.zrzur.com). Nothing to install |
| Windows, macOS, Linux | [zrzur.com/download](https://zrzur.com/download), or the [newest release](https://github.com/zrzur/native/releases/latest) with checksums |
| Android | The [APK of the newest release](https://github.com/zrzur/mobile/releases/latest). It is not in a store yet |
| iPhone and iPad | No download yet. The web app can be added to the home screen |
| Your own server | [self-hosted](https://github.com/zrzur/self-hosted), with Docker Compose |

The installers are not code-signed yet, so Windows and macOS ask before the first start. Every release says what to press.

## Every project

### The apps

| Project | What it is | Built with | Newest |
|---|---|---|---|
| [web](https://github.com/zrzur/web) | Zrzur in the browser | Solid.js, TypeScript | [![web](https://img.shields.io/github/v/release/zrzur/web?label=)](https://github.com/zrzur/web/releases) |
| [native](https://github.com/zrzur/native) | Zrzur for Windows, macOS and Linux | Rust, GPUI | [![native](https://img.shields.io/github/v/release/zrzur/native?label=)](https://github.com/zrzur/native/releases) |
| [mobile](https://github.com/zrzur/mobile) | Zrzur for Android, iPhone and iPad | Expo, React Native | [![mobile](https://img.shields.io/github/v/release/zrzur/mobile?label=)](https://github.com/zrzur/mobile/releases) |
| [voice](https://github.com/zrzur/voice) | Zrzur Voice: voice rooms only, light enough to run while you play | Rust, Slint | [![voice](https://img.shields.io/github/v/release/zrzur/voice?label=)](https://github.com/zrzur/voice/releases) |
| [cafe](https://github.com/zrzur/cafe) | Zrzur Café: voice and chat on a gaming café's own network | Rust, Slint | [![cafe](https://img.shields.io/github/v/release/zrzur/cafe?label=)](https://github.com/zrzur/cafe/releases) |

### The server

| Project | What it is | Built with | Newest |
|---|---|---|---|
| [backend](https://github.com/zrzur/backend) | API, live events, files and media | Rust | [![backend](https://img.shields.io/github/v/release/zrzur/backend?label=)](https://github.com/zrzur/backend/releases) |
| [self-hosted](https://github.com/zrzur/self-hosted) | Run a Zrzur of your own | Docker Compose | [![self-hosted](https://img.shields.io/github/v/release/zrzur/self-hosted?label=)](https://github.com/zrzur/self-hosted/releases) |

### For builders

| Project | What it is | Built with | Newest |
|---|---|---|---|
| [sdk-js](https://github.com/zrzur/sdk-js) | `@zrzur/sdk`, the library for bots and apps | TypeScript | [![npm](https://img.shields.io/npm/v/%40zrzur%2Fsdk?label=)](https://www.npmjs.com/package/@zrzur/sdk) |
| [hooks](https://github.com/zrzur/hooks) | [hooks.zrzur.com](https://hooks.zrzur.com): design a message and send it through a webhook | TypeScript, Vite | Always the newest |
| [quran-bot](https://github.com/zrzur/quran-bot) | A bot that recites the Quran in a voice room, around the clock | Node.js, LiveKit | No release yet |

### Around it

| Project | What it is |
|---|---|
| [website](https://github.com/zrzur/website) | The source of [zrzur.com](https://zrzur.com), with the blog and the guides |
| [desktop](https://github.com/zrzur/desktop) | The desktop app up to 26.5.0. Since 27.0.0 it is [native](https://github.com/zrzur/native) |

## Every release, explained

Each release page says what is new in plain words, what was repaired, and which file is for which system.

| Version | Date | What it brought |
|---|---|---|
| [27.0.3](https://github.com/zrzur/native/releases/tag/v27.0.3) | 24 December 2026 | Repairs for the developer portal and for Arabic on Discover |
| [27.0.2](https://github.com/zrzur/native/releases/tag/v27.0.2) | 24 December 2026 | Zrzur Voice inside the desktop app, and a streamer mode that hides the whole app |
| [27.0.1](https://github.com/zrzur/native/releases/tag/v27.0.1) | 21 December 2026 | Desktop: about 120 MB of memory at rest instead of about 1 GB |
| [**27.0.0**](https://zrzur.com/blog/zrzur-27) | 19 December 2026 | A new desktop app, written in Rust |
| [**26.5.0**](https://zrzur.com/blog/zrzur-26-5) | 12 December 2026 | Encrypted direct messages, a safer inbox, stickers, scheduled messages and leagues |
| [**26.4.0**](https://zrzur.com/blog/zrzur-26-4-0) | 9 December 2026 | Tournaments, teams, applications and a calendar |
| [26.3.6](https://github.com/zrzur/web/releases/tag/v26.3.6) | 5 December 2026 | Tickets, Ignore and official servers for verified bots |
| [**26.3.3**](https://zrzur.com/blog/zrzur-26-3-3) | 29 November 2026 | Profiles coloured by their banner, smooth motion, steadier calls |
| [26.3.0](https://github.com/zrzur/web/releases/tag/v26.3.0) | 26 November 2026 | Profile frames that move, activity with real pictures |
| [**26.2.0**](https://github.com/zrzur/web/releases/tag/v26.2.0) | 20 November 2026 | Events, saved messages, and moving a server over from a template |
| [26.0.0](https://github.com/zrzur/web/releases/tag/v26.0.0) | 8 November 2026 | The first public release |

**How the numbers work.** `27.0.3` is the release line and the release in it. Pre-releases end in `-beta.N`, and tags are `v` plus the version. The parts do not all move together: a repair for the desktop app alone gives only the desktop app a new number. Zrzur Voice and Zrzur Café count on their own from `0.1.0`, and `@zrzur/sdk` follows semantic versioning on npm.

## Build on it

- **A bot or an app:** start at [developers.zrzur.com](https://developers.zrzur.com). `npm install @zrzur/sdk` brings the library
- **A native app of your own:** [Zrzur Core](https://github.com/zrzur/native/blob/dev/docs/BUILD-ON-CORE.md) is the Rust core of our desktop app
- **A server of your own:** the [self-hosting guide](https://github.com/zrzur/self-hosted/blob/main/docs/self-hosting.md)
- **For your game panel:** [Bloxent](https://github.com/bloxent), our extensions for Pterodactyl v2

## Who builds Zrzur

Zrzur is a volunteer, open-source project. Its founder builds it alongside work and school and pays for the servers, hosting and services personally. There is no company behind it, no full-time team and no salary.

So an update, a repair or a reply can take a while. We read every report, we do not promise dates we cannot keep, and we write down what we have not tried yet.

Thank you to everyone who shares Zrzur, suggests ideas, reports problems or contributes code. To help with the running costs: [Zrzur on Ko-fi](https://ko-fi.com/zrzur).

## Take part

- **Something is broken, or you have an idea:** open an issue in the project it belongs to
- **A security problem:** please not as an issue. Follow the [security policy](https://github.com/zrzur/.github/blob/main/SECURITY.md)
- **You want to change something:** read the [contributing guide](https://github.com/zrzur/.github/blob/main/CONTRIBUTING.md) first
- **You want to talk:** join the [official server](https://zrzur.cc/zrzur)
- **Anything else:** support@zrzur.com

## Where Zrzur comes from

Zrzur is built on **Stoat**, the open-source chat software that used to be called Revolt. We took these versions as our starting point and have developed them on our own since:

| Zrzur | Started from | Version |
|---|---|---|
| backend | [stoatchat/stoatchat](https://github.com/stoatchat/stoatchat) | `v0.16.2` |
| web | [stoatchat/for-web](https://github.com/stoatchat/for-web) | `stoat-for-web-v0.16.3` |
| desktop | [stoatchat/for-desktop](https://github.com/stoatchat/for-desktop) | `v1.5.4` |
| self-hosted | [stoatchat/self-hosted](https://github.com/stoatchat/self-hosted) | |
| sdk-js | stoat.js, © Pawel Makles and contributors | |
| native | Written for Zrzur; parts ported from Zrzur Web and Stoat | |
| mobile | Written for Zrzur; parts taken from Zrzur Web | |
| voice | Written for Zrzur; not based on a Stoat or Revolt client | |

The server is licensed under AGPL-3.0 or later, the apps under AGPL-3.0 only (as their upstream code grants), and the library under MIT. Each repository says it in its `LICENSE`, and those that hold code of others keep the notices in `NOTICE` and list our changes in `MODIFICATIONS.md`.

Zrzur is an independent project and is not affiliated with Stoat, stoat.chat or Revolt Platforms Ltd. Please do not report Zrzur issues to the Stoat team.

---

<div dir="rtl" align="right">

## بالعربية

### ما هو زرزور

**بيت مفتوح المصدر للأصدقاء والمجتمعات.** تنشئ سيرفرًا وتدعو من تحب، ثم تتحدثون: كتابةً أو صوتًا أو بمشاركة الشاشة. وهو مشروع تطوعي.

- **سيرفرات** بقنوات نصية وصوتية ومواضيع ومنتديات وأدوار وصلاحيات
- **صوت وفيديو ومشاركة شاشة**، مع مفاتيح تعمل واللعبة أمامك
- **للمجتمعات:** بطولات وفرق وفعاليات وطلبات انضمام وتذاكر دعم وإشراف تلقائي
- **خصوصية:** يمكن تشفير الرسائل المباشرة والمجموعات من طرف إلى طرف
- **Discover:** سيرفرات عامة يجدها الجميع وينضمون إليها
- **بوتات وتطبيقات** عبر واجهة برمجية مفتوحة
- **في كل مكان:** في المتصفح، وعلى ويندوز وماك ولينكس، وعلى أندرويد

التطبيقات بسبع لغات، والعربية فيها من اليمين إلى اليسار. ولا إعلانات.

### كيف تحصل عليه

- **في المتصفح:** افتح [app.zrzur.com](https://app.zrzur.com) دون تثبيت شيء
- **ويندوز وماك ولينكس:** من [صفحة التنزيل](https://zrzur.com/ar/download)
- **أندرويد:** ملف APK من [أحدث إصدار](https://github.com/zrzur/mobile/releases/latest)، فالتطبيق ليس في المتجر بعد
- **آيفون وآيباد:** لا يوجد تنزيل بعد، ويمكنك إضافة تطبيق الويب إلى الشاشة الرئيسية
- **على سيرفرك الخاص:** من مستودع [self-hosted](https://github.com/zrzur/self-hosted)

### المشاريع

- **[web](https://github.com/zrzur/web)** تطبيق المتصفح، و**[native](https://github.com/zrzur/native)** تطبيق الكمبيوتر، و**[mobile](https://github.com/zrzur/mobile)** تطبيق الهاتف
- **[voice](https://github.com/zrzur/voice)** للغرف الصوتية فقط، وهو خفيف أثناء اللعب، و**[cafe](https://github.com/zrzur/cafe)** لمقاهي الألعاب على شبكتها الداخلية
- **[backend](https://github.com/zrzur/backend)** السيرفر نفسه، و**[self-hosted](https://github.com/zrzur/self-hosted)** لتشغيل زرزور على سيرفرك
- **[sdk-js](https://github.com/zrzur/sdk-js)** مكتبة البوتات، و**[hooks](https://github.com/zrzur/hooks)** لتصميم رسائل الويب هوك، و**[quran-bot](https://github.com/zrzur/quran-bot)** بوت القرآن الكريم

### الإصدارات

لكل إصدار صفحة تشرح الجديد وما أُصلح، وأي ملف يناسب جهازك. تجد القائمة أعلاه في قسم [Every release, explained](#every-release-explained)، وشرح الإصدارات الكبيرة بالعربية في [مدونة زرزور](https://zrzur.com/ar/blog).

### من يبني زرزور

زرزور مشروع تطوعي مفتوح المصدر. يبنيه مؤسسه إلى جانب عمله ودراسته، ويتحمّل شخصيًا تكاليف السيرفرات والاستضافة والخدمات. لا تقف خلفه شركة ولا فريق متفرغ، ولا راتب فيه.

لذلك قد يتأخر أحيانًا تحديث أو إصلاح أو رد، لكننا نقرأ كل بلاغ. ولا نعد بمواعيد لا نستطيع الوفاء بها، ونكتب بوضوح ما لم نجرّبه بعد.

شكرًا لكل من يشارك زرزور أو يقترح فكرة أو يبلّغ عن خطأ أو يساهم بالشيفرة. وللمساعدة في تكاليف التشغيل: [زرزور على Ko-fi](https://ko-fi.com/zrzur).

</div>
