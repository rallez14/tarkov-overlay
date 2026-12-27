# Tarkov Price Overlay

Shows two prices on every item in Escape from Tarkov, as soon as an inventory is open. No hotkeys.

- **Blue, top:** what you get on the flea market, after the listing fee
- **Green, bottom:** the best trader offer at your loyalty levels

The better deal is bright, the other one dimmed. Items the overlay is not sure about get no label.

Prices are for what is on the tile: a whole stack, a pack with the rounds in it, a half-used medkit or
key, a worn armour. **~** marks an estimate, for example a modified gun, which is priced as sold by default.
Items you wear, special slots, insured items and items bound to a hotkey are labelled too.

A few items look exactly the same but sell for different prices, like the "Safe" keys. They get **~** when
the prices are close and no label otherwise.

The seasonal flea market starts locked. Until players can sell there, only trader prices are shown.

## Use

1. Download [tarkov-overlay.exe](https://github.com/rallez14/tarkov-overlay/releases/latest/download/tarkov-overlay.exe)
   and run it. It opens the settings and keeps running in the system tray when you close
   them. Click the icon to get them back.
2. Set the game to **Borderless**. An overlay cannot draw over exclusive fullscreen.
3. Pick your game mode and trader levels. A click raises a level, a right click lowers it.

Prices come from [tarkov.dev](https://tarkov.dev). [Tarkov Market](https://tarkov-market.com) can be
selected instead and needs your own PRO API key, which is stored encrypted for your Windows account. The
settings show whether the key was accepted and when the prices were updated. While the chosen source does
not work, prices of tarkov.dev are shown.

## Updates

The app looks for a new version when it starts and every few hours, downloads it in the background and
switches to it while the game is closed and the settings are not open. Nothing to click, settings stay.
**Restart now** in the settings does it at once, and **Install updates automatically** turns all of it off.

Only versions signed by the maker are installed. If a new version does not start, the previous one comes
back. Keep the program in a folder you can write to, like Documents. Otherwise the settings only tell you
that there is a new version.

Windows warns about an unknown publisher when you start a copy downloaded with a browser. That happens
once, not with updates.

## Is it safe?

The app takes pictures of the game window, like OBS does, and draws its own window on top. It does not
open the game process, read its memory or files, or send it any input.

Battlestate Games does not endorse it, and the license agreement restricts third-party software that
retrieves information shown by the game. **Use it at your own risk.**

## Limits

- Game language must be English, in any other one most items get no label
- HDR is not supported. Image filters that darken the picture hide the tiles from the overlay
- Any aspect ratio works. Windows 10 may draw a yellow frame around the game while it is captured
- Dog tags get no label, they carry the name of a player. Neither do guns that a player renamed
- Attachments and loaded rounds are not added to the price of a gun, nor rounds to a magazine
- A worn item loses its label while the mouse is over it
- The durability of guns is not shown on their tiles, so a worn gun sells for less than its label says
- Only items found in raid can be sold on the flea market, the label does not check that
- Armour is priced with its default plates, removed plates are not noticed
- Items added by a new patch get no label until the next update of the app
