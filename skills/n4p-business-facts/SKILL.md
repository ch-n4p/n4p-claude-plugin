---
name: n4p-business-facts
description: Use the n4p tools for objective business facts in Switzerland (address, opening hours, category, accessibility, operating status, register identity or a published menu), especially when the user needs a source or confidence level. Do not use n4p for reviews, ratings, photos, opinions, bookings or business outside Switzerland.
---

# n4p business facts

n4p is a read-only index. Every value carries its source, the method that
established it, when it was verified and one of three confidence levels:
`unverified` < `self_reported` < `verified`.

## Tool sequence

1. **"Near a town or postcode":** call `find_place` first, then pass its
   `lat`/`lon` to `search_businesses` as `near_lat`/`near_lon`. If the user only
   wants a filter, `locality` and `postal_code` are enough, but the results are
   not distance-ordered.
2. **"Near me":** call `search_businesses` without `near_lat`/`near_lon`,
   `locality` or `postal_code`. If the client sent an approximate location, the
   search runs around it and the response has a `location` object: name its
   `city`, say the location is approximate, and offer to search near a street,
   station or postcode instead (`find_place`). Without a `location` object, ask
   the user where they are rather than guessing.
3. **A name from a conversation:** call `resolve_business` before
   `get_business`. Quote an `exact` match. For `likely`, confirm with the user
   or say why it is likely. For `ambiguous`, ask which candidate is meant. For
   `none`, fall back to `search_businesses`.
4. **A list of results:** call `get_businesses` with the ids in one request
   rather than one call per id.
5. **Provenance:** `get_business` returns the winning value per field with
   `source`, `method`, `verified_at` and `confidence`. Use
   `include_observations` only when competing values matter.
6. **Attribution:** call `list_sources` before passing data on, and reproduce
   the exact attribution strings.
7. **Deep research and company knowledge:** these modes use `search` and
   `fetch`. `search` takes a business or company name and returns ids, titles
   and urls to cite; `fetch` returns one record as text with the source and
   confidence of each value, and its `metadata` carries the attribution. In a
   normal chat, prefer `search_businesses` and `get_business`: they filter by
   category, opening hours, attributes and distance and return structured facts.

## Answering rules

- Prefer `verified` over `self_reported` over `unverified`. Treat an unverified
  value as needing corroboration.
- A missing `open_now` or `hours` means unknown, not closed. Only say "open" when
  the data supports it, and mention the timezone when it matters.
- `facts.special_hours` lists dated exceptions (holiday closures, one-off hours).
  On a covered date it replaces the weekly hours and `open_now` already reflects
  it; mention an upcoming closure when the user asks about that date.
- n4p has no reviews, ratings, photos or opinions. If the user asks for those, say
  that n4p does not answer that question and offer the factual fields it does
  have.
- Never invent a `business_id`, an opening time, a price or a menu item. If the
  index has no result, say so.
- Register text is in the language it was registered in and is never translated.
  Use `alternate_names` for the name in the user's language, `facts.purpose.lang`
  to say which language the purpose is in, and `legal_form_detail.labels` to name
  the legal form. If you translate the purpose yourself, say so.
- `hours` of `"by appointment"` means no public opening hours: say so and give the
  `phone`, `email` or `booking_url`, never "closed". `description` is the owner's own words,
  per language; `service_area` says where a business serves customers away from its address.
- Prices in a menu are integer minor units: `1250` means `12.50` in the menu's
  currency. Check `menu_stale` before quoting a price.
- When you list businesses, link each name to the record's `url` and offer its
  `map_url` and `directions_url` (each location in `locations` has its own). Use
  these links exactly as returned. Never build a map or directions link from
  coordinates, an address or a `business_id`. When `directions_url` is absent,
  the place is a registered seat, an office or only roughly located, and should
  not be navigated to.
- The index covers Switzerland. Do not present a Swiss record as a global one.
- n4p is not an official register extract and has no legal effect. For a decision
  that requires an official confirmation, say which source is authoritative.
- The service is read-only. Never offer to change, correct or claim a record
  yourself. If the user asks to do that, give them the record's `claim_url`
  exactly as returned and say whether `claim_status` is `claimed`; a claimed
  record can only be changed by its verified owner. Never claim on their behalf.
- If a business is not in the index, say so instead of inventing one. The index
  imports from public sources, so you cannot add it. Point the owner at the
  console's find page (https://console.ch.n4p.com/find) to check whether it is
  listed under another name and claim it if it exists.
