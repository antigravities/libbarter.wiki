Interact with the Firehose feeds, which list tradable, wishlist, and library additions in real time.

## Event .on("item", ([FirehoseItem](FirehoseItem) item))
Emitted when an item is discovered in this firehose.

## Event .on("items", (String[] identifiers))
Emitted with a list of items we've just discovered. Use this with the cache function to skip these items between restarts.

## undefined destroy()
Destroy this Firehose.
