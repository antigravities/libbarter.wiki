## Properties (example object)
```
LimitedItem {
    id: 176,
    title: 'Depths of Fear :: Knossos',
    title_extra: null, // if the item has been marked as having the "same name" as a different title, this is the distinguisher
    type: 'Game',
    platform:
     { isSteam: true,
       name: 'Steam',
       appid: 252570,
       store: 'https://store.steampowered.com/app/252570',
       achievements: 13,
       cards: 8,
       areCardsMarketable: true },
    collections: { tradable: undefined, wishlists: 24, library: 284 },
    isBundled: true,
    bundles: { all: 2, current: 0, packages: 0 },
    isGiftLink: false,
    retail: { id: null, bundle: [Object] },
    price: { usd: 5.99, usdHighest: 5.99, eur: 5.99, eurHighest: 5.99 },
    reviews: { rating: 64, total: 312 },
    url: 'https://barter.vg/i/176',
    _Symbols:
     { WISHLIST: '⭐',
       TRADEABLE: '⇄',
       LIBRARY: '📚',
       CARDS: '🎴',
       ACHIEVEMENTS: '🏆',
       BUNDLES: '✽' },
}
```

## async [Item](Item) getFullItem()
Get the full /i/ (Item) page for this item.