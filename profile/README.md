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
- **In the browser**, as an app for Windows, macOS and Linux, and on Android, iPhone and iPad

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
| [desktop](https://github.com/zrzur/desktop) | The app for Windows, macOS and Linux | Electron |
| [mobile](https://github.com/zrzur/mobile) | The app for Android, iPhone and iPad | Expo, React Native |
| [sdk-js](https://github.com/zrzur/sdk-js) | `@zrzur/sdk`, the library for bots and apps | TypeScript |
| [self-hosted](https://github.com/zrzur/self-hosted) | Run your own server | Docker Compose |
| [website](https://github.com/zrzur/website) | The source of zrzur.com | Solid.js, Vite |

Each has two branches: `main` is the released version, `beta` is what comes next. Every repository keeps a `CHANGELOG.md`, and its releases are on GitHub Releases.

## Versions

Zrzur products share one version in the form **YY.M.N**: the year (`26` is 2026), the release line within that year, and the release in that line, for example **26.3.5**. Pre-releases add `-beta.N`, and every repository tags a release as `v` plus the version. The library `@zrzur/sdk` follows semantic versioning on npm.

## Who builds Zrzur

Zrzur is a volunteer, open-source project. I build it in my free time, alongside school, and I pay for the servers, hosting and services out of my own pocket, with no salary or guaranteed income.

I work from 6 am to 5 pm, then I have school until 10 pm. Zrzur gets the time that is left after that.

So an update, a fix or a reply can sometimes take a while. That's not because Zrzur doesn't matter to me. My time and resources are limited.

Zrzur isn't a big company with a budget or a full-time team. It grows step by step, and I won't promise dates I can't keep.

Thank you to everyone who supports Zrzur by sharing it, suggesting ideas, reporting bugs or contributing code. It means a lot. ❤️ If you want to help with the running costs: [Support Zrzur on Ko-fi](https://ko-fi.com/zrzur).

<p dir="rtl" align="right">بدي أوضح شغلة مهمة عن مشروع زرزور (Zrzur)، حتى الكل يفهم طبيعة المشروع والجهد اللي عم أبذله فيه.</p>

<p dir="rtl" align="right">زرزور مشروع تطوعي مفتوح المصدر، وأنا عم أشتغل عليه بوقتي وجهدي وعم أتحمّل تكاليف تشغيله من مصروفي الشخصي.</p>

<p dir="rtl" align="right">أنا لسه عندي مدرسة ودراسة ومسؤوليات يومية، ومع هيك بحاول أخصص أكبر قدر ممكن من وقت فراغي لتطوير زرزور. أحياناً بشتغل عليه بعد المدرسة ولساعات متأخرة من الليل، وحتى بأيام العطل والإجازات بقضي جزء كبير من وقتي بتطوير المنصة وإصلاح المشاكل وتحسين الخدمات.</p>

<p dir="rtl" align="right">أنا عم إشتغل من الساعة 6 الصبح للساعة 5 العصر، وبعدين عندي مدرسة لحد الساعة 10 بالليل، وزرزور بشتغل عليه بالوقت اللي بيضل بعد هيك.</p>

<p dir="rtl" align="right">والموضوع مو بس وقت وتعب. أنا كمان عم أدفع من جيبتي تكاليف الخوادم (Servers) والاستضافة والخدمات اللازمة حتى يضل زرزور شغّال ومتاح للمستخدمين. يعني المشروع عم ياخد مني وقت وجهد ومصاريف شخصية، وكل هالشي عم أعمله بشكل تطوعي، مو مقابل راتب أو مردود مالي مضمون.</p>

<p dir="rtl" align="right">أنا عم حاول أوازن بين المدرسة والدراسة وحياتي الشخصية وبين تطوير المشروع وتحمّل تكاليفه. ولهيك ممكن أحياناً أتأخر بتحديث أو إصلاح مشكلة أو الرد على الرسائل، مو لأن المشروع مو مهم عندي، بالعكس، لكن لأن عندي التزامات ووقت وإمكانيات محدودة.</p>

<p dir="rtl" align="right">زرزور بالنسبة إلي مو مجرد موقع إلكتروني، بل مشروع عم أبنيه خطوة بخطوة، وعم أستثمر فيه من وقتي وجهدي ومصروفي الشخصي لأني مؤمن بفكرته وبمستقبله.</p>

<p dir="rtl" align="right">ما بدي حدا يفهم إن زرزور شركة كبيرة وراها ميزانية ضخمة أو فريق موظفين متفرغين على مدار الساعة. هو مشروع تطوعي عم يكبر تدريجياً، وكل تطوير فيه بده وقت وشغل وتكاليف.</p>

<p dir="rtl" align="right">أنا ما عم أطلب من حدا يتحمّل مسؤولياتي، لكن بطلب من الجميع يتفهّموا طبيعة المشروع ويحترموا الوقت والجهد المبذول فيه.</p>

<p dir="rtl" align="right">رح ضل أعمل اللي بقدر عليه حتى يتطور زرزور ويصير أفضل، لكن بدون ما أوعد بمواعيد أو التزامات أكبر من قدرتي.</p>

<p dir="rtl" align="right">وشكراً لكل شخص عم يدعم زرزور، سواء بالمشاركة أو الاقتراحات أو الإبلاغ عن الأخطاء أو المساهمة بالتطوير. دعمكم وتفهّمكم بيعنوا إلي الكثير. ❤️</p>

## Take part

- **Found a bug?** Open an issue in the repository it belongs to.
- **Found a security problem?** Do not open an issue. Follow the [security policy](https://github.com/zrzur/.github/blob/main/SECURITY.md).
- **Want to change something?** Read the [contributing guide](https://github.com/zrzur/.github/blob/main/CONTRIBUTING.md) and the repository's own `CONTRIBUTING.md` first.
- **Building a bot or an app?** Start at [developers.zrzur.com](https://developers.zrzur.com).
- **Want to talk?** Join the [official server](https://zrzur.cc/zrzur).
- **Anything else:** support@zrzur.com
- ☕ Support the running costs: [ko-fi.com/zrzur](https://ko-fi.com/zrzur)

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

The server is licensed under AGPL-3.0 or later, the apps under AGPL-3.0 only (as their upstream code grants), and the library under MIT. Every repository keeps the original copyright notices in `NOTICE` and lists our changes in `MODIFICATIONS.md`.

Zrzur is an independent chat platform based on the open-source Stoat software (formerly Revolt), licensed under AGPL-3.0 or later. Zrzur is not affiliated with Stoat, stoat.chat or Revolt Platforms Ltd. Please do not report Zrzur issues to the Stoat team.
