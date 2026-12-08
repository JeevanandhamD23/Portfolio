<h1 align="center">Jeevanandham D: Portfolio</h1>

<p align="center">
  My personal portfolio, built with <a href="https://www.gatsbyjs.com/" target="_blank">Gatsby</a> and hosted on <a href="https://www.netlify.com/" target="_blank">Netlify</a>.
</p>

<p align="center">
  Design and original code by <a href="https://github.com/bchiang7/v4" target="_blank">Brittany Chiang (v4)</a>, used with credit under the MIT license.
</p>

![Portfolio screenshot](./screenshot.png)

## Editing content

| What              | Where                                 |
| ----------------- | ------------------------------------- |
| Experience        | `content/jobs/<Company>/index.md`     |
| Featured projects | `content/featured/<Project>/index.md` |
| Other projects    | `content/projects/*.md`               |
| Hero / About text | `src/components/sections/`            |
| Email & socials   | `src/config.js`                       |
| Resume            | `static/resume.pdf`                   |

In `content/projects`, set `showInProjects: false` to list a project only on the `/archive` page.

## Set up

1. Use the Node version in `.nvmrc`

   ```sh
   nvm install
   ```

2. Install dependencies

   ```sh
   yarn
   ```

3. Start the development server

   ```sh
   npm start
   ```

## Build for production

```sh
npm run build
npm run serve
```
