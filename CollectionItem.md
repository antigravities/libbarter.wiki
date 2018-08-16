Returned as part of an array from [Barter.getCollection](Barter#async-collectionitem-getcollectionstring-user-string-type--t)

## Properties (example object)
```
CollectionItem {
  id: 121, // the item ID
  sku: '242820', // the item's SKU (AppID in the case of Steam items)
  title: '140', // the item's title
  type: 'Game', // the item's type
  collections: { tradable: 149, wishlist: 15, library: 564 }, // number of people who have this item in their tradable, wishlist, library, respectively
  tags: [], // "tags" for this item, i.e. pending trade
  bundles: 6 // number of times this item has been bundled
}
```

## async [Item](Item) getFullItem()
Get the full /i/ (Item) page for this item.