<p align="center">
  <a href="https://zrzur.com"><img src="https://zrzur.com/brand/banner.png" alt="Zrzur" width="720"></a>
</p>

<h3 align="center">Where your people gather.</h3>

<p align="center">
  <a href="https://zrzur.com">Website</a> ·
  <a href="https://app.zrzur.com">Open the app</a> ·
  <a href="https://zrzur.com/download">Download</a> ·
  <a href="https://developers.zrzur.com">Developers</a> ·
  <a href="https://zrzur.cc/zrzur">Official server</a> ·
  <a href="https://discover.zrzur.com">Discover servers</a> ·
  <a href="https://zrzur.com/blog">Blog</a>
</p>

## What Zrzur is

Zrzur (زرزور) is an open-source home for friends and communities. You make a server, invite your people, and talk: in text channels, on voice, or with your screen shared.

- **Servers** with text and voice channels, roles and permissions
- **Voice and screen sharing**, with keys that work while a game is in front
- **Files, link previews, reactions, replies** and a message history you can go back through
- **Discover**: public servers that anyone can find and join
- **Bots and apps** through an open API, with slash commands, buttons and forms
- **Everywhere**: in the browser, as an app for Windows, macOS and Linux, and on Android, iPhone and iPad

In Arabic, every screen reads from right to left, and English and German get the same care. The app follows your device's language.

<p dir="rtl" align="right">
زرزور مكان مفتوح المصدر للأصدقاء والمجتمعات: سيرفرات بقنوات نصية وصوتية، ومشاركة الشاشة، وأدوار وصلاحيات. في المتصفح وعلى ويندوز وماك ولينكس، وبلغات كثيرة.
</p>

## Why it is open

- **You can read every line.** The server, the apps and the website are public.
- **You can run your own.** [self-hosted](https://github.com/zrzur/self-hosted) holds what a server of your own needs.
- **You can build on it.** Bots and apps use the same API as our own app, through [sdk-js](https://github.com/zrzur/sdk-js).

## The repositories

| Repository | What it is | Built with |
| --- | --- | --- |
| [backend](https://github.com/zrzur/backend) | REST API, real-time events, files, media proxy | Rust |
| [web](https://github.com/zrzur/web) | The app in the browser, also a PWA | Solid.js, TypeScript |
| [desktop](https://github.com/zrzur/desktop) | The app for Windows, macOS and Linux | Tauri 2 (Rust, TypeScript) |
| [mobile](https://github.com/zrzur/mobile) | The app for Android, iPhone and iPad | Expo, React Native |
| [voice](https://github.com/zrzur/voice) | Zrzur Voice: voice rooms only, light enough to run while you play | Rust, Slint, LiveKit |
| [sdk-js](https://github.com/zrzur/sdk-js) | `@zrzur/sdk`, the library for bots and apps | TypeScript |
| [self-hosted](https://github.com/zrzur/self-hosted) | Run your own server | Docker Compose |
| [website](https://github.com/zrzur/website) | The source of zrzur.com | Solid.js, Vite |

In most repositories `main` is the released version and `beta` is what comes next (`voice` has only `main`). Release notes are on GitHub Releases, and most repositories also keep a `CHANGELOG.md`.

## Versions

Zrzur products share one version in the form **YY.M.N**: the year (`26` is 2026), the release line within that year, and the release in that line, for example **26.4.0**. Pre-releases add `-beta.N`, and a release is tagged `v` plus the version. The library `@zrzur/sdk` follows semantic versioning on npm, and Zrzur Voice has its own `0.x` version.

## Who builds Zrzur

Zrzur is a volunteer, open-source project. Its founder builds it alongside school and pays for the servers, hosting and services personally. There is no salary and no guaranteed income.

Time and resources are limited, so an update, a fix or a reply can take a while. That does not mean Zrzur matters less. Zrzur is not a company with a budget or a full-time team: it grows step by step, and we do not promise dates we cannot keep.

Thank you to everyone who shares Zrzur, suggests ideas, reports bugs or contributes code. If you want to help with the running costs: [Support Zrzur on Ko-fi](https://ko-fi.com/zrzur).

<div dir="rtl" align="right">

### من يبني زرزور

زرزور مشروع تطوعي مفتوح المصدر. يبنيه مؤسسه إلى جانب دراسته، ويتحمّل شخصيًا تكاليف الخوادم والاستضافة والخدمات، دون راتب أو دخل مضمون.

ولأن الوقت والإمكانات محدودة، قد يتأخر أحيانًا تحديث أو إصلاح أو ردّ، وليس ذلك لأن زرزور أقل أهمية. زرزور ليس شركة بميزانية وفريق متفرغ؛ إنه ينمو خطوة بعد خطوة، ولا نَعِد بمواعيد لا نستطيع الوفاء بها.

شكرًا لكل من يشارك زرزور أو يقترح الأفكار أو يبلّغ عن الأخطاء أو يساهم بالشيفرة. ومن أراد المساعدة في تكاليف التشغيل: [ادعم زرزور على Ko-fi](https://ko-fi.com/zrzur).

</div>

## Take part

- **Found a bug?** Open an issue in the repository it belongs to.
- **Found a security problem?** Do not open an issue. Follow the [security policy](https://github.com/zrzur/.github/blob/main/SECURITY.md).
- **Want to change something?** Read the [contributing guide](https://github.com/zrzur/.github/blob/main/CONTRIBUTING.md) and the repository's own `CONTRIBUTING.md` first.
- **Building a bot or an app?** Start at [developers.zrzur.com](https://developers.zrzur.com).
- **Want to talk?** Join the [official server](https://zrzur.cc/zrzur).
- **Anything else:** support@zrzur.com
- **Support the running costs:** [ko-fi.com/zrzur](https://ko-fi.com/zrzur)

## Where Zrzur comes from

Zrzur is built on **Stoat**, the open-source chat software that used to be called Revolt. We took these versions as our starting point and have developed them on our own since:

| Zrzur | Started from | Version |
| --- | --- | --- |
| backend | [stoatchat/stoatchat](https://github.com/stoatchat/stoatchat) | `v0.16.2` |
| web | [stoatchat/for-web](https://github.com/stoatchat/for-web) | `stoat-for-web-v0.16.3` |
| desktop | [stoatchat/for-desktop](https://github.com/stoatchat/for-desktop) | `v1.5.4` |
| self-hosted | [stoatchat/self-hosted](https://github.com/stoatchat/self-hosted) | |
| sdk-js | stoat.js, © Pawel Makles and contributors | |
| mobile | Written for Zrzur; parts taken from Zrzur Web | |
| voice | Written for Zrzur; not based on a Stoat or Revolt client | |

The server is licensed under AGPL-3.0 or later, the apps under AGPL-3.0 only (as their upstream code grants), and the library under MIT. Every repository keeps the original copyright notices in `NOTICE` and lists our changes in `MODIFICATIONS.md`.

Zrzur is an independent chat platform based on the open-source Stoat software (formerly Revolt), licensed under AGPL-3.0 or later. Zrzur is not affiliated with Stoat, stoat.chat or Revolt Platforms Ltd. Please do not report Zrzur issues to the Stoat team.
