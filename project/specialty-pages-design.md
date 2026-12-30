# Permanent Specialty Pages: Design Detail

> The full detail behind [[specialty-pages]], the short note for Lauren (HRE-8, HRE-25). This one is for whoever builds the pages. It covers the matching rules, what the Studio can override, the 2027 tagging in Arctic, and what happens to the per-date pages. Nothing here is built yet.
>
> The 2027 tagging in this note was read from Arctic on December 17, 2026.

## What changes

Today each specialty date has its own page, and the address has the river and the date in it, such as `/specialty/the-pickpockets-yampa-2027-06-21`. Next year's date gets a new address.

Each band or trip type will have one page instead. Its address has no river and no date in it, such as `/specialty/the-pickpockets` or `/specialty/stargazing`. The page says who the band is or what the trip is. Under that it lists every upcoming date with the river, the dates and a Book button. Each date links to the river trip page for the day by day details. A page with no upcoming dates stays up and says so.

The Specialty page keeps its five sections. Each date in a section links to its band or trip type page.

## How a page finds its dates

Each page has a list of Arctic keywords, set once in the Studio. A departure shows on the page when all of these are true:

- It has one of the page's keywords.
- It is bookable online.
- It is not canceled and does not have the `Charter` keyword.
- Its trip type belongs to a trip that has a page on the site.

Nothing else ties a date to a page. The site reads Arctic again about once a minute, so a date that is added or tagged in Arctic shows up without anyone opening the Studio.

There are two kinds of page.

| Kind of page | Keyword it uses | Example |
|---|---|---|
| Trip type | The keyword Holiday already uses | Stargazing uses `SG`. Women's River & Yoga uses `WT`. |
| Band | A new keyword for that band, added next to `MT` | The Pickpockets could use `Pickpockets`. |

A band needs its own keyword because `MT` only says the date is a music trip. It does not say which band.

A date shows on one page only. If its keywords match a band page and a trip type page, the band page wins. If they match two trip type pages, the one whose section comes first on the Specialty page wins.

Arctic lists upcoming departures only. A date drops off its page once it has run.

## What comes from Arctic and what the Studio can override

These come from Arctic and nobody types them on the site:

- The start and end dates
- The river trip the date runs on
- The length in days
- The price for that length
- The seats left
- The Book button

These are typed once in the Studio, on the page, and kept from year to year:

- The name of the band or trip type
- The page address
- The section of the Specialty page it belongs to
- The Arctic keywords
- The write-up
- The photo

A single date can still have its own entry in the Studio, on the river trip under Specialty Departures. It is only needed when Arctic cannot say something:

- **Booked by phone only.** A date that is not bookable online never reaches the site from Arctic. An entry with this box ticked is the only way it gets onto a page. The BIPOC Westwater trip is the example.
- **Minimum age, price and length.** These win over Arctic when they are filled in. Arctic's price belongs to the trip type and not to the date, so a sliding scale date needs its price typed.
- **A note for that date.** One line, such as a guest teacher's name.

## What changes in Arctic

For each specialty departure:

1. Add the keyword for its page. That is `SG`, `WT` or the band's keyword. Keep `Special` and `MT` as they are today.
2. Turn on online booking, or tell Darius the date is booked by phone.

The departure's name in Arctic no longer shows on the site. The page's name shows instead.

For a new band or a new kind of trip, choose a keyword and add a page in the Studio with that keyword, a write-up and a photo. Until the page exists, a date tagged `MT` still shows under Canyon Concerts on the Specialty page with its Arctic name, and links to the river trip.

Nothing needs doing on the site at the start of a new season. Next year's departures appear when they are tagged.

### The 2027 departures today

| Departure in Arctic | Starts | Keywords today | What it would need |
|---|---|---|---|
| Yampa River Pompe & Honey Music Trip | May 15 | `MT`, `Special` | The band's keyword |
| Yampa River Del Sol Quartet Music Trip | Jun 5 | `Special` | `MT` and the band's keyword |
| Yampa River Pickpockets Music Trip | Jun 21 | `Special` | `MT` and the band's keyword |
| Westwater/Ruby Canyon Theoretical Blonde Music Trip | Jul 22 | `MT`, `Special` | The band's keyword |
| Lodore Canyon The Last Wild Buffalo Muisic Trip | Aug 26 | `MT`, `Special` | The band's keyword |
| Five Stargazing Specials (Yampa, Lodore, Cataract, Desolation, Labyrinth) | May 26 to Sep 27 | `SG`, `Special` | Nothing |
| Women's River & Yoga Trip in Lodore Canyon | Jul 9 | `WT`, `AT`, `Female Guides` | Nothing. It has `AT` as well, so check that is meant. |
| Women's River & Yoga Trip in Lodore Canyon | Aug 12 | `Special`, `Female Guides` | `WT` |
| Westwater/Ruby Canyon LGBTQ+ Affinity | Aug 20 | `AT`, `LGBTQ`, `Special` | Nothing |
| Westwater/Ruby BIPOC Trip | Aug 13 | Not bookable online | A phone-only entry in the Studio, if it stays off online booking |

Six more departures have `Special` and no keyword that puts them on a page: Boats, Buddha, and the Blues (May 10), Glen Canyon Institute (Jul 1), Kayak Workshop (Jul 12), Author Series with Craig Childs (Aug 23) and the two Extended Hiking trips (Sep 13 and Sep 17). Six departures are tagged `Adult` for Adults Only. Any of these can have a page by the same rule if Holiday wants one.

## The per-date pages from November 19

The 11 per-date pages go away when the permanent pages ship. Each old address forwards to its band or trip type page, and the rows in [[redirect-map]] that point at a date page change to the permanent address.

None of the 11 dates has a write-up in the Studio yet, so no text is lost. The write-up for each date that Justin was asked for becomes one write-up per band or trip type.

All 11 dates have a photo. A band's photo moves to its page. The five stargazing photos stay with their dates and show beside each date in the list.

## Open questions

The four questions for Lauren are in [[specialty-pages]].
