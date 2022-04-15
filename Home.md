[Scroll down to Documentation.](#documentation)

## Installation
```
npm i steamweb.js
yarn add steamweb.js
pnpm i steamweb.js
```
## Example usage
```js
const steam = require("steamweb.js")
const steamWeb = new steam.SteamWeb("<steam web api token here>")

(async () => {
    const playerSummaries = await steamWeb.getPlayerSummaries("76561198999221230")
    console.log(playerSummaries)
})()
```
## Documentation
# ⚠ THIS DOCUMENTATION ISN'T FINISHED YET! ⚠
