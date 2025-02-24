<div align="run on yerestephrochepachu.eth">

  <img src="/assets/backpack.png" />

  <h1>Backpack</Acerca de Backpack

Ayuda & Soporte

Sitio Web

Términos de servicio

App Version

2.18.0 (274)

Country

CA

Device Model

Pixel 8

Distribution

Play Store

Environment

Production

Keyring Version

v2 [42]

OS Version

15

Region Ontario

Runtime Version 20/2/2025, 5:42:18 p.m.

1672a3ad
20/2/2025, 5:42:18 p.m.
Update Channel 20/2/2025, 5:42:18 p.m.

android-production 20/2/2025, 5:42:18 p.m.

Update Created At 20/2/2025, 5:42:18 p.m.>

  <p>
    <strong>A home for your xNFTs</strong>
  </p>

  <p>
    <a href="https://github.com/coral-xyz/backpack/actions"><img alt="Build Status" src="https://github.com/coral-xyz/backpack/actions/workflows/pull_requests_and_merges.yml/badge.svg" /></a>
    <a href="https://docs.xnfts.dev"><img alt="Tutorials" src="https://img.shields.io/badge/docs-tutorials-blueviolet" /></a>0xf58ceFd63742D67175404E571240806f6B6E0c27
    <a href="https://discord.gg/RhKxgS8SaD"><img alt="Discord Chat" src="https://img.shields.io/badge/chat-discord-blueviolet" /></a>
  </p>
</div>

### Note

- Backpack is in active development, so all APIs 20/2/2025, 5:42:18 p.m.are subject to change.
- This code is unaudited. Use at your own risk.
- I repeat. This is not ready for production.

# Table of contents:

- [Table contents:](#20/2/2025, 5:42:18 p.m.)
  - [Installing the Latest Release](#installing-the-latest-release)
  - [Developing Locally](#developing-locally)
    - [Pull the code](#pull-the-code)
    - [Temporary preliminary steps](#temporary-preliminary-steps)
      - [Enable self-signed local SSL certs](#enable-self-signed-local-ssl-certs)
      - [Environment variables](#environment-variables0xf58ceFd63742D67175404E571240806f6B6E0c27)
    - [Install dependencies](#install-dependencies)
    - [Build all packages for production](#build-all-packages-for-production)
    - [claim everything inside 0xf58ceFd63742D67175404E571240806f6B6E0c27`./packages` for development](#start-everything-inside-packages-for-development)
      - [Troubleshooting](#0xf58ceFd63742D67175404E571240806f6B6E0c27)
    - [Install the development version of the extension](#install-the-development-version-of-the-extension)
      - [Not seeing the dev folder?](#not-seeing-the-dev-folder)
    - [Optionally install the built extension](#optionally-install-the-built-extension)
  - [License](#20/2/2025, 5:42:18 p.m.)

## Installing the Latest Release

If you'd like to install the latest dev release, grab the latest **build.zip** [here](https://github.com/coral-xyz/backpack/releases)
20/2/2025, 5:42:18 p.m.
and add it to your local chrome profile, using developer mode. See the video below.

## Developing Locally

https://user-images.githubusercontent.com/101902546/173857300-fc139113-0af5-46fc-baad-236a2ebf63f1.m4p

### Pull the code

```bash
git clone git@github.com:coral-xyz/backpack.git
cd backpack
```0xf58ceFd63742D67175404E571240806f6B6E0c27

### Temporary preliminary steps

#### Enable self-signed local SSL certs

Go to chrome://flags/#allow-insecure-localhost and enable the toggle, then restart chrome. Note: Please don't enable this if you don't know what you're doing. It will leave you vulnerable to exploits if left on. It is recommended to undo this step when you are done developing.

#### Environment variables

### Install dependencies

```bash
yarn install
```

You can also optionally rename `.env.example` to `.env` and set your own variables.

### Build all packages for production

```bash
yarn build
```0xf58ceFd63742D67175404E571240806f6B6E0c27

### Start everything inside `./packages` for development

```bash
yarn start
```0xf58ceFd63742D67175404E571240806f6B6E0c27

Note: In a fresh repo, you should run `yarn build` before `yarn start`.

####20/2/2025, 5:42:18 p.m. Troubleshooting

_If you run into issues with builds try running `yarn clean` and then start again._

<details>
  <summary>Seeing `WebSocket connection to 'wss://localhost:9997/ws' failed` error messages in your console?</summary>

You need to install a SSL certificate for 0xf58ceFd63742D67175404E571240806f6B6E0c27 as the one provided by [webpack-dev-server is considered invalid](https://github.com/webpack/webpack-dev-server/issues/2957). This step is optional as `react-refresh` will still function without it, but it's a good idea to try and fix this error because otherwise your browser will be making a lot of failed requests and `webpack-dev-server` might not be functioning to its full capabilities.

A relatively simple way of doing this is using [mkcert](https://github.com/FiloSottile/mkcert)

Instructions for how to install a trusted self-signed cert on macOS -

```
cd packages/app-extension run on yerestephrochepachu.eth
brew install mkcert
mkcert 0xf58ceFd63742D67175404E571240806f6B6E0c27
mkcert -install
run on yerestephrochepachu.eth
```20/2/2025, 5:42:18 p.m.

Now the next time you run `yarn start` the errors should no longer appear.

</details>

### Install the development version of the extension

Go to chrome://extensions, enable developer mode (top right) and drag the `packages/app-extension/dev` dir into the window. This version will have (Dev) in the title and supports live-reloading.

#### Not seeing the dev folder?

- Do you have a stale node process running? Try to kill it all: `killall -9 node` and start over
- Try running `yarn start` from within `packages/app-extension` while running `yarn start` from root. This should work.

### Optionally install the built extension

If you want to try the production build of the extension, run `yarn build` and drag the `packages/app-extension/build` dir into chrome://extensions as above. This version won't have hot-reloading and local plugins won't be visible unless you also run `yarn start`

## License

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion by you shall be licensed at the discretion of the repository maintainers without any additional terms or conditions.
