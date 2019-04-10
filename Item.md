Returned from [Barter.getItem()](https://github.com/antigravities/libbarter/wiki/Barter#async-item-getitemnumber-id)

## Properties (example object)
```
Item {
  id: 1,
  platform: // platform-specific info
   { id: 1,
     name: 'Steam',
     isSteam: true,
     store: 'https://store.steampowered.com/app/212680/',
     appid: 212680,
     achievements: 0,
     cards: 8,
     cards_marketable: true, // Whether this app has been banned or not
     trailer:
      { base: 'https://steamcdn-a.akamaihd.net/steam/apps/82021/movie480',
        webm:
         'https://steamcdn-a.akamaihd.net/steam/apps/82021/movie480.webm',
        mp4:
         'https://steamcdn-a.akamaihd.net/steam/apps/82021/movie480.mp4' },
     tags:
      [ 'Adventure',
        'Casual',
        'Indie',
        'RPG',
        'Simulation',
        'Strategy',
        'Sci-fi',
        'Singleplayer',
        'Atmospheric',
        'Space',
        'Pixel Graphics',
        'Great Soundtrack',
        'Survival',
        'Difficult',
        'Rogue-like',
        '2D',
        'Rogue-lite',
        'Perma Death',
        'Replay Value',
        'macOS',
        'Linux',
        'Real-Time with Pause' ] },
  title: 'FTL: Faster Than Light',
  title_extra: '', // if the item has been marked as having the "same name" as a different title, this is the distinguisher
  titles:
   { title: 'FTL: Faster Than Light',
     alt: 'FTL: Faster Than Light',
     formatted: 'FTL Faster Than Light',
     extra: '' },
  bundles: { available: 0, packages: 0, rebundled: 0, all: 2 },
  given_away: false,
  giveaway_count: 0,
  cv: 149.85, // SteamGifts CV
  collections:
   { tradable: 21,
     wishlist: 108,
     library: 893,
     blacklist: 29,
     revoked: 2 },
  updated: 2019-04-09T06:15:01.000Z,
  released: 2012-09-14T00:00:00.000Z,
  price:
   { usd: { price: 9.99, highest: 9.99, lowest: 2.49 }, // United States Dollar
     eur: { price: 9.99, highest: 9.99, lowest: 2.49 }, // Euro
     rmb: { price: 2900, highest: 2900, lowest: 700 },  // Chinese Yuan Renminbi
     updated: 2019-04-10T17:39:01.000Z },
  owners: 2689239,
  players: 2335417,
  reviews: { rating: 96, total: 44211 },
  os: { windows: true, mac: true, linux: true },
  type: 'Game'
}
```