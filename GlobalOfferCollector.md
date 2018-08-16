**extends EventEmitter**

Periodically gets the global offer index and will notify you of new or updated offers.

## undefined destroy()
Destroys this GlobalOfferCollector, clearing all intervals.

## Event .on("offer", ([FeedOffer](FeedOffer) offer))
Sent when an offer is sent or updated. See [FeedOffer](FeedOffer)