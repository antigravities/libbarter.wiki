Returned from [Barter.getOffers()](https://github.com/antigravities/libbarter/wiki/Barter#async-limitedoffer-getoffersstring-id).

## Properties (example object)
```
LimitedOffer {
  id: 4318,
  from: LimitedUser,
  to: LimitedUser,
  created: 2015-04-01T08:35:58.000Z,
  expires: 2015-04-08T08:36:47.000Z,
  updated: 2015-04-01T09:17:18.000Z,
  wasCountered: false,
  counter: null, // ID of counter
  isCounter: true,
  original: undefined,
  actor: null,
  isFailed: false,
  isDeclined: false,
  declineReason: null,
  failureReasons: { to: null, from: null },
  url: 'https://barter.vg/u/my/4318',
  status: 'completed'
}
```