The "landing point" of all API calls. This is where all of the base data comes from. You shouldn't try instantiating any of the attached classes yourself.

## new Barter(Number cacheTime = 300, String? myCookie)
Create a new instance. Set `myCookie` to run actions in the context of your user account.

## async [User](User) getUser(String? id)
Get a [User](User) based on their hex ID. If you have set a cookie, omit the `id` value to get your own profile.

## async Object<String, [LimitedOffer](LimitedOffer)> getOffers(String? id)
Get a list of a user's [LimitedOffer](LimitedOffer)s based on their hex ID. If you have set a cookie, omit the `id` value to get your own offers.

## async [Offer](Offer) getOffer(Number id)
Get an [Offer](Offer) based on its ID.

## async [CollectionItem](CollectionItem)[] getCollection(String? user, String type = "t")
Get the Collection of a User. Values for `type` generally are `t`, `w`, and `l`.

## async [Item](Item) getItem(Number id)
Get an Item based on its ID.

## [GlobalOfferCollector](GlobalOfferCollector) getGlobalOfferCollector(Number pollTime = 30000, String[] cache = [])
Periodically gets the global offer index and will notify you of new or updated offers. See [GlobalOfferCollector](GlobalOfferCollector) for details.

## async [User](User) getUserBySteamID(String steamid)
Gets a User from a Steam ID, using /steam/xxxx/json.

## [Firehose](Firehose) getFirehose(String target, String[] ignore = [], Number pollTime = 300000)
Get a Firehose. `target` is usually `wishlists`, `libraries`, or `tradables`.