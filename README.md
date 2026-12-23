# György Komáromi

Hi! I'm a senior full-stack developer in Cluj-Napoca, Romania. I build front-ends with Vue 3, Nuxt, React and TypeScript, and the Node.js APIs behind them.

Lately I've been making small tools that catch mistakes people don't notice, for example in docs or in code that an AI wrote. I build them with Claude Code.

## New projects

### [the-docs-said-so](https://github.com/komaromiGyorgy/the-docs-said-so)

Docs can be wrong, and an AI that reads them can get it wrong too. I tried that with one question about Nuxt. With the docs page in front of it, Claude Opus 5.6 went from 10 right answers out of 10 to 1, because of one wrong sentence:

<img src="https://raw.githubusercontent.com/komaromiGyorgy/the-docs-said-so/main/docs/opus.svg" width="480" alt="Ten tries each for Claude Opus 5.6 on the same question. From memory, without the docs: 10 of 10 right. After reading the docs page: 1 of 10 right. After reading it with one sentence fixed: 10 of 10 right.">

### [rude-host](https://github.com/komaromiGyorgy/rude-host)

Tests scripts that people paste into their websites, like a chat button or a cookie bar. It puts your script on 14 web pages that misbehave on purpose and tells you what broke.

It also prints rules that you can paste into an AI prompt. Claude Haiku 5.5 wrote a feedback widget six times without them, and every draft broke somewhere. With the rules it wrote five more, and none of them broke.

### [gy-rgy](https://github.com/komaromiGyorgy/gy-rgy)

Finds the place where software breaks names like mine: `gy-rgy`, `GyÃ¶rgy`, `Gy?rgy`. If you have a broken name, [paste it into this page](https://komaromigyorgy.github.io/gy-rgy/) and see what happened to it.

I also ran it on nine small apps that AI models wrote. Two of them got all twelve test names right.

### [stuck-in-staging](https://github.com/komaromiGyorgy/stuck-in-staging)

Finds the tickets that were merged into staging and haven't fully reached main. For each one you get the `git cherry-pick` that brings it over.

## What I work with

- **Front-end:** Vue 3, React, TypeScript, Nuxt 4 (layers, Nitro, static generation), Quasar, Pinia, Vite, Tailwind CSS, GSAP, web components
- **Back-end:** Node.js, Express, Nitro, Laravel, DynamoDB, SQL
- **Testing:** Vitest, Playwright (end-to-end and visual regression), Cypress
- **Delivery:** AWS (S3, CloudFront, ECS), GCP, Docker, GitHub Actions
- **Certificate:** Official Vue.js Developer Certification (certificates.dev, 2024)

## Vue packages and older projects

- [vue-magic-zoom](https://github.com/komaromiGyorgy/vue-magic-zoom): an image zoom lens for Vue 3
- [vue-mark-image](https://github.com/komaromiGyorgy/vue-mark-image): click an image to drop pins on it (on npm it's called `vue-pin-image`)
- [imagekit-vue3](https://github.com/komaromiGyorgy/imagekit-vue3): an unofficial ImageKit SDK for Vue 3, ported from the official Vue 2 one
- [DeepLinker](https://github.com/komaromiGyorgy/DeepLinker): tells you if a deep link opened a native app

## Contact

[LinkedIn](https://www.linkedin.com/in/gy%C3%B6rgy-kom%C3%A1romi-406037118/) or komaromigy40@gmail.com
