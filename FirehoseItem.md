An item emitted from the Firehose `item` event.

## Properties (example object)
```
FirehoseItem {
  user: LimitedUser,
  title: "Vengeful Bat Dungeon Crawler",
  id: 92014,
  lineItem: "54110014"
}
```

## async [Item](Item) getFullItem()
Get the full item linked to this FirehoseItem