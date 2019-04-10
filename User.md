Returned from [Barter.getUser()](https://github.com/antigravities/libbarter/wiki/User) or LimitedUser.getFullUser().

## Properties (example object)
```
User {
  id: 'a0',
  steamid: '76561198164997231',
  avatar: 'https://steamcdn-a.akamaihd.net/steamcommunity/public/images/avatars/41/41d0a0ca20c6b460c10e03c6ff8ef23bc6bb7f9d_full.jpg',
  available: true,
  unavailable: false,
  wants:
   { tradeable: false, // Wants items in tradeable
     library: false,
     without_cards: true,
     givenaway: false,
     currently_bundled: false,
     above_rating: 0 }, // Above Steam review score
  item_limit: 6, // Item limit per side
  auto_update: 1, // Whether this profile should be updated automatically
  enhancedbarter: { setting: -1, updated: 1533817661 }, // Unsure what this does, Barter please clarify
  sasara: false // Unsure what this does, Barter please clarify
}
```

## String toString()
Returns a human-readable string of this User, usually in the form of "hexid (steamid)".