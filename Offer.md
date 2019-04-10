###### extends AbstractOffer

Returned from [Barter.getOffer()](https://github.com/antigravities/libbarter/wiki/Barter#async-offer-getoffernumber-id) or LimitedOffer.getFullOffer() or [FeedOffer.getFullOffer()](https://github.com/antigravities/libbarter/wiki/FeedOffer#async-offer-getfulloffer)

## Properties (example object)
```
Offer {
  id: 10,
  as: 'a0',
  from: LimitedUser,
  to: LimitedUser,
  isMultiUser: false,
  created: 2015-01-21T15:02:50.000Z,
  updated: 2015-02-19T14:32:02.000Z,
  opened: true,
  items:
   { from: OfferItem[],
     to: OfferItem[],
     fromSelect: 1, // how many items to select from each side
     toSelect: 1 },
  isAutomated: false,
  url: 'https://barter.vg/u/my/o/10',
  status: 'declined',
  declineReason: 'no reason selected'
}
```

## Methods

### String toString(bool showMetadata = true)
Get a human-readable representation of this Offer, optionally with item metadata (cards, WL/Ts, etc...)