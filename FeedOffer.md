###### extends AbstractOffer

Returned as a response to a [GlobalOfferCollector](GlobalOfferCollector)

## Properties (example object)
```
FeedOffer {
  id: '2255332', // offer's ID
  from: LimitedUser, // who sent the offer
  to: LimitedUser, // who received the offer
  items: {
    from: [
       {
          platform_id: "1",
          barter_id: 19859,
          title: "Sniper Elite 4
       }
    ],
    fromSelect: 1, // items the "to" user should select from the "from" side
    to: [ see above ],
    toSelect: 2 // items the "to" user should select from the "to" side
  },
  expires: 2018-08-31T22:36:58.000Z,
  updated: 2018-08-16T22:36:48.000Z,
  status: 'pending'
}
```

## async [Offer](Offer) getFullOffer()
Get the full offer associated with this FeedOffer