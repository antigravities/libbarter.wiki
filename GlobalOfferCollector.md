**extends EventEmitter**

Periodically gets the global offer index and will notify you of new or updated offers.

## undefined destroy()
Destroys this GlobalOfferCollector, clearing all intervals.

## Event .on("offer", ([FeedOffer](FeedOffer) offer))
Sent when an offer is sent or updated. See [FeedOffer](FeedOffer)

## Event .on("offers", (String[] offers))
Emitted with a list of items we've just discovered. Use this with the cache function to skip these items between restarts.