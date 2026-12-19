# River Link

A browser puzzle game: dig a river to join two lakes without going over your budget.

## How to play

- **Hold** on the grass to dig a river section. Each section costs **£100**.
- Keep holding and slide to dig the next section.
- **Trees** and **rocks** can't be dug, so you have to go around them.
- **Tap** a dug section to fill it back in and get your money back.
- Join the two lakes within the budget to win. Use the shortest route for 3 stars.

There are 10 levels, and each one is harder than the last. Every level can be finished within its budget.
Ducks, rabbits, deer, foxes and frogs live on the map. They run away when you dig near them.

## Play it

**https://mightymagpie84.github.io/river-link/**

### Install it as an app (works offline)

Open the link above once while online, then:

- **iPhone / iPad (Safari):** tap Share → **Add to Home Screen**.
- **Android (Chrome):** tap ⋮ → **Install app** (or **Add to Home screen**).
- **Laptop (Chrome / Edge):** click the install icon in the address bar.

After that, River Link opens from its own icon, full screen, with no internet needed.
New versions download automatically the next time it's opened online.

## Files

- `index.html`: the whole game, with no dependencies.
- `manifest.webmanifest` and `icons/`: the app's name and icons, used when it's installed.
- `sw.js`: offline support. It saves the game on the device.
  Change `VERSION` in it whenever you change any file, so installed copies pick up the update.
