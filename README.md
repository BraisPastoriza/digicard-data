# DigiCard App card data

English card data for the Digimon Card Game, read by
[DigiCard App](https://github.com/BraisPastoriza/digi_card_app) and published
here as static files in the shapes of the Heroicc API:

- `bulk-data.json` — the index, like `/bulk-data`, linking the current dump
- `bulk-data/en-<date>.json` — every English printing
- `releases/en.json` and `releases/en/<id>.json` — the releases and their cards
- `images/` — card and release images the Heroicc API does not serve yet
- `alysion/` — the same files for Digimon Alysion, the app's second game:
  its BD boosters (each with the cards of the BT of its number), its SD
  starter decks with ST-1 to ST-8, promos P-001 to P-040, and its own
  restrictions. Alysion cards Heroicc has no data for are converted from
  digimoncard.io; a card with no art there yet is published without an image

It is built with Heroicc's open-source database,
[niamu/digimon-card-game](https://github.com/niamu/digimon-card-game), from
the same sources as the [Heroicc API](https://heroi.cc/docs/api), with the
newest sets added. The build script and steps are in the app's repository,
under `tool/card_data/`.

## Licence and attribution

Card images, card text and related imagery are the intellectual property of
© Akiyoshi Hongo, Toei Animation and © BANDAI.

Original content provided by Heroicc, and the data in this repository derived
from it, is shared under the Creative Commons Attribution-NonCommercial-
ShareAlike 4.0 International licence
([CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)).

This project is not affiliated with, endorsed by, or connected to Bandai Namco
Entertainment, Toei Animation or Heroicc.
