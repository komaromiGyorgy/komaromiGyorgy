<h1>
  <a href="https://github.com/komaromiGyorgy/gy-rgy">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="name-dark.svg">
      <img src="name.svg" width="846" alt="György Komáromi">
    </picture>
  </a>
</h1>

That's my name after careless software has printed it. The blue letters are the right ones, and György is my first name.

I'm a senior full-stack developer in Cluj-Napoca, Romania. I build front-ends with Vue 3, Nuxt, React and TypeScript, and the Node.js APIs behind them. You can reach me on [LinkedIn](https://www.linkedin.com/in/gy%C3%B6rgy-kom%C3%A1romi-406037118/) or at komaromigy40@gmail.com.

On the side I make small tools that find mistakes like the one in my name. I build them with Claude Code.

<table>
  <tr>
    <th align="left" width="30%">What goes wrong</th>
    <th align="left" width="70%">What I made for it</th>
  </tr>
  <tr>
    <td valign="top">Software breaks a name</td>
    <td valign="top"><a href="https://github.com/komaromiGyorgy/gy-rgy"><b>gy-rgy</b></a> follows a name through an app and shows where it breaks, and why. I had Claude write nine small apps, and only two of them got all twelve test names right.</td>
  </tr>
  <tr>
    <td valign="top">An AI repeats a mistake from the docs</td>
    <td valign="top"><a href="https://github.com/komaromiGyorgy/the-docs-said-so"><b>the-docs-said-so</b></a> collects wrong sentences from official docs, each with proof. Claude Opus 5.6 got one question right ten times out of ten. With the docs page in front of it, it was right only once.</td>
  </tr>
  <tr>
    <td valign="top">A widget breaks on somebody else's website</td>
    <td valign="top"><a href="https://github.com/komaromiGyorgy/rude-host"><b>rude-host</b></a> tries your widget on 14 difficult pages. Claude Haiku 5.5 wrote one six times, and every draft broke somewhere. With the rules from rude-host in its prompt, the next five worked on every page.</td>
  </tr>
  <tr>
    <td valign="top">An npm package only works for its author</td>
    <td valign="top"><a href="https://github.com/komaromiGyorgy/ts-package-template"><b>ts-package-template</b></a> and <a href="https://github.com/komaromiGyorgy/vue-package-template"><b>vue-package-template</b></a> are starting points for your own package. They install it in an empty project and run the examples from your README there. I made 15 mistakes in each. Lint, types and tests found 4 and 3 of them, and this check found the rest.</td>
  </tr>
  <tr>
    <td valign="top">A finished ticket never leaves staging</td>
    <td valign="top"><a href="https://github.com/komaromiGyorgy/stuck-in-staging"><b>stuck-in-staging</b></a> finds the ticket and gives you the <code>git cherry-pick</code> that brings it to main. It also notices when only the last fix is missing.</td>
  </tr>
</table>

<table>
  <tr>
    <th align="left" width="30%">Area</th>
    <th align="left" width="70%">What I work with</th>
  </tr>
  <tr>
    <td valign="top">Front-end</td>
    <td valign="top">Vue 3, Nuxt 4 (layers, Nitro, static generation), React, TypeScript, Quasar, Pinia, Vite, Tailwind CSS, GSAP, web components</td>
  </tr>
  <tr>
    <td valign="top">Back-end</td>
    <td valign="top">Node.js, Express, Nitro, Laravel, DynamoDB, SQL</td>
  </tr>
  <tr>
    <td valign="top">Testing</td>
    <td valign="top">Vitest, Playwright (end-to-end and visual regression), Cypress</td>
  </tr>
  <tr>
    <td valign="top">Delivery</td>
    <td valign="top">AWS (S3, CloudFront, ECS), GCP, Docker, GitHub Actions</td>
  </tr>
  <tr>
    <td valign="top">Certificate</td>
    <td valign="top">Official Vue.js Developer Certification (certificates.dev, 2024)</td>
  </tr>
</table>

My older packages for Vue 3 are [vue-magic-zoom](https://github.com/komaromiGyorgy/vue-magic-zoom) (an image zoom lens), [vue-mark-image](https://github.com/komaromiGyorgy/vue-mark-image) (click an image to drop pins on it, `vue-pin-image` on npm) and [imagekit-vue3](https://github.com/komaromiGyorgy/imagekit-vue3) (an unofficial ImageKit SDK, ported from the official Vue 2 one). [DeepLinker](https://github.com/komaromiGyorgy/DeepLinker) tells you if a deep link opened a native app.
