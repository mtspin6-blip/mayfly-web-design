---
title: "Schema Markup for Local Business: A 6-Step How-To"
description: "Schema markup for local business, step by step: a fill-in worksheet of Google's required fields, format rules for hours and phone, and how to test it."
excerpt: A step-by-step guide to LocalBusiness schema for Montana small businesses, with a fill-in worksheet, a copyable JSON-LD template and a testing checklist.
category: AI Search
readTime: 7 min read
pillar: ai-search
format: how-to
primaryKeyword: schema markup for local business
cta: Get My Local Business Schema Built
sources:
  - title: "Local Business (LocalBusiness) Structured Data: Google Search Central"
    url: https://developers.google.com/search/docs/appearance/structured-data/local-business
  - title: "Carousels (Beta) Structured Data: Google Search Central"
    url: https://developers.google.com/search/docs/appearance/structured-data/carousels-beta
  - title: "Intro to How Structured Data Markup Works: Google Search Central"
    url: https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data
  - title: "General Structured Data Guidelines: Google Search Central"
    url: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
  - title: "AI Features and Your Website: Google Search Central"
    url: https://developers.google.com/search/docs/appearance/ai-features
  - title: Optimizing your website for generative AI features on Google Search
    url: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
  - title: "Tips to improve your local ranking on Google: Google Business Profile Help"
    url: https://support.google.com/business/answer/7091?hl=en
  - title: "LocalBusiness: Schema.org Type"
    url: https://schema.org/LocalBusiness
  - title: "Announcing Schema Markup Validator: validator.schema.org (beta): Schema.org Blog"
    url: https://blog.schema.org/2021/05/21/announcing-schema-markup-validator-validator-schema-org-beta/
  - title: "Structured Data Markup Helper: Search Console Help"
    url: https://support.google.com/webmasters/answer/3069489?hl=en
  - title: "Google Structured Data Markup Helper Is Outdated: Search Engine Roundtable"
    url: https://www.seroundtable.com/google-structured-data-markup-helper-32426.html
  - title: "Marking Up Your Site with Structured Data: Bing Webmaster Tools"
    url: https://www.bing.com/webmasters/help/marking-up-your-site-with-structured-data-3a93e731
  - title: "Introducing JSON-LD Support in Bing Webmaster Tools: Bing Webmaster Blog"
    url: https://blogs.bing.com/webmaster/august-2018/Introducing-JSON-LD-Support-in-Bing-Webmaster-Tools
  - title: "Webmaster Guidelines: Bing Webmaster Tools"
    url: https://www.bing.com/webmasters/help/webmaster-guidelines-30fba23a
  - title: "Introducing Schema.org: Bing, Google and Yahoo Unite to Build the Web of Objects: Bing Blogs"
    url: https://blogs.bing.com/search/2011/06/02/introducing-schema-org-bing-google-and-yahoo-unite-to-build-the-web-of-objects
  - title: "Temporarily Pause or Disable a Website: Google Search Central"
    url: https://developers.google.com/search/docs/crawling-indexing/pause-online-business
faq:
  - q: Should a service-area business with no storefront still use LocalBusiness schema?
    a: Usually, yes. Schema.org's areaServed property lets you describe the towns or region you cover, like Missoula and the Bitterroot. Google still lists address as required, and markup has to match what visitors can see. So mark up only the address details you actually show on the page, and keep them identical to your Business Profile.
  - q: Does LocalBusiness schema replace a Google Business Profile?
    a: No. Google says local results lean mainly on relevance, distance and prominence, and you can't pay for a better spot. Schema backs up the details on your own website so search engines read them cleanly. Keep both, and make them say the same name, address, phone and hours, word for word.
  - q: Can I add review stars to my own business's schema markup?
    a: You can add the code, but it won't earn stars. Google recommends review and aggregateRating markup only for sites that collect reviews about other businesses, and pages with self-serving reviews aren't eligible for the star feature. Ask happy customers for Google reviews on your Business Profile instead.
  - q: How do I mark up multiple locations or seasonal hours?
    a: Give each location its own page and its own LocalBusiness block with that spot's address, phone and hours. For seasonal hours, add an openingHoursSpecification with validFrom and validThrough dates in YYYY-MM-DD format. A shop that closes for winter, for example, can mark those exact dates instead of leaving stale hours up.
date: "2026-12-07"
author: Mayfly Web Design
draft: false
---

Schema markup for local business is a short block of JSON-LD code. It tells Google and Bing your business name, address, phone, hours and location in a format machines read without guessing. [Google requires](https://developers.google.com/search/docs/appearance/structured-data/local-business) only name and address. Phone, hours, geo coordinates and URL are recommended. So pick the most specific business type, match what's on your page and Google Business Profile, run the Rich Results Test, then publish.

Below you'll find a fill-in worksheet, a template to copy, and the checks to run before it goes live.

## What is local business schema in SEO, and what can it realistically do?

Structured data is a standard way to label what's on a page so a search engine doesn't have to infer it. Think of it as a filled-out form stapled to your homepage. LocalBusiness is the [schema.org type](https://schema.org/LocalBusiness) for a physical business or a branch of one.

One block works across search engines. [Bing, Google and Yahoo launched schema.org together in June 2011](https://blogs.bing.com/search/2011/06/02/introducing-schema-org-bing-google-and-yahoo-unite-to-build-the-web-of-objects) as a shared vocabulary.

Now the honest part. Markup makes you eligible for richer search results. It doesn't promise them. Google's [intro to structured data](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data) points to Rotten Tomatoes measuring a 25% higher click-through rate on pages enhanced with structured data. The same page says rich results aren't guaranteed.

Schema doesn't decide the map pack, either. Google says [local results come mainly from relevance, distance and prominence](https://support.google.com/business/answer/7091?hl=en), and you can't pay your way up. That work happens in your [Google Business Profile](/blog/how-to-get-google-business-profile/). Schema backs up the same facts on your own site. We cover the common myths in [how schema markup actually works](/blog/how-does-schema-markup-work/), so we won't repeat them here.

## Step 1: Which LocalBusiness type should you choose?

Pick the narrowest label that's true. [Google asks](https://developers.google.com/search/docs/appearance/structured-data/local-business) for the most specific subtype available, like Restaurant or DaySpa, and it doesn't support the additionalType property. Two types honestly fit? List both in an array, like `["Store", "AutomotiveBusiness"]`.

[Schema.org's LocalBusiness page](https://schema.org/LocalBusiness) lists the main branches. These cover most Montana service businesses:

- HomeAndConstructionBusiness for trades, contractors and home repair
- AutomotiveBusiness for repair shops and dealers
- FoodEstablishment for restaurants, cafes and bakeries
- HealthAndBeautyBusiness for salons and spas
- ProfessionalService for offices that sell expertise
- LodgingBusiness for hotels, lodges and cabins
- MedicalBusiness for clinics
- Store for retail

Click any of them on schema.org to see if there's an even closer match underneath.

Nothing fits? Use plain LocalBusiness. A general type that's right beats a specific one that's wrong.

## Step 2: Which details do you need to gather before writing any code?

Good schema markup for local business starts with the data, not the code. The status column below comes from [Google's LocalBusiness documentation](https://developers.google.com/search/docs/appearance/structured-data/local-business). The schema.org-only rows come from [schema.org](https://schema.org/LocalBusiness). Google's [general guidelines](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) also say a few recommended fields that are complete and accurate beat many that are half right. So leave a row blank before you guess.

| Property | Google status | Format rule | Where you find it | Skip if |
|---|---|---|---|---|
| @type | Every block needs one | Most specific subtype, array if two fit | Step 1 above | Never skip |
| name | Required | Your business name as shown on the page | Page header, Business Profile | Never skip |
| address (streetAddress, addressLocality, addressRegion, postalCode, addressCountry) | Required | Fill as many sub-properties as you can, e.g. MT and US | Contact page, Business Profile | Never skip |
| telephone | Recommended | Country code plus area code, e.g. +1-406-XXX-XXXX | Site footer, Business Profile | You have no public phone |
| url | Recommended | A working link to this location's page | Your browser's address bar | Never skip |
| geo | Recommended | Latitude and longitude, 5 or more decimal places | Pin on your door in Google Maps | You can't get a precise pin |
| openingHoursSpecification | Recommended | Full English day names, hh:mm times, 00:00 to 23:59 for 24 hours, 00:00 to 00:00 for closed, YYYY-MM-DD for seasonal dates | Hours on your page, Business Profile | You have no posted hours |
| priceRange | Recommended | Under 100 characters, e.g. $$ | Your own pricing | You can't state it honestly |
| menu, servesCuisine | Recommended | Restaurants and food businesses | Your menu page | You're not a food business |
| areaServed | Schema.org only | Towns or region you cover | Your service-area page | Customers only come to you |
| sameAs | Schema.org only | URLs of your other profiles | Business Profile, social pages | You have no other profiles |
| hasMap | Schema.org only | A link to your map | Google Maps share link | Optional |
| review, aggregateRating | Recommended for review sites only | Reviews of other businesses | Not applicable | It's your own business (see Step 5) |

Notice where the values come from. Almost every row lives on your own page or in your Business Profile. If those two disagree, fix that before you write a line of code.

## Step 3: How do you format hours, phone and coordinates so Google accepts them?

Phone numbers need the [country code and area code](https://developers.google.com/search/docs/appearance/structured-data/local-business). For a US number, that's +1-406-XXX-XXXX, not (406) XXX-XXXX.

Coordinates need at least five decimal places for both latitude and longitude, per the [same Google page](https://developers.google.com/search/docs/appearance/structured-data/local-business). Drop a pin right on your front door in Google Maps and copy the numbers it shows. Round to two decimals and you've put yourself in the next neighborhood.

Hours trip people up most. Use full English day names and 24-hour hh:mm times. Then follow [Google's rules](https://developers.google.com/search/docs/appearance/structured-data/local-business) for the odd cases:

- Open past midnight: keep it in one specification with a closing time after midnight, like opens 18:00, closes 02:00.
- Open 24 hours: opens 00:00, closes 23:59.
- Closed that day: opens and closes both set to 00:00.
- Seasonal: add validFrom and validThrough dates in YYYY-MM-DD format.

That last rule matters in Montana. Say you run a fly shop that cuts hours after Labor Day, or a rental outfit that only opens for ski season. A seasonal block looks like this:

```json
{
  "@type": "OpeningHoursSpecification",
  "dayOfWeek": ["Saturday", "Sunday"],
  "opens": "HH:MM",
  "closes": "HH:MM",
  "validFrom": "YYYY-MM-DD",
  "validThrough": "YYYY-MM-DD"
}
```

Two smaller rules round it out. [priceRange has to stay under 100 characters](https://developers.google.com/search/docs/appearance/structured-data/local-business). And url has to be a link that actually loads.

## Step 4: Should you use a schema markup generator or write the JSON-LD yourself?

Either works, as long as the output is JSON-LD. [Google generally recommends JSON-LD](https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data). It sits in its own script tag, apart from your visible HTML, and it's the format most people find easiest to maintain.

Generators are fine for a first draft. Google's own [Structured Data Markup Helper](https://support.google.com/webmasters/answer/3069489?hl=en) still has a live help page and can output JSON-LD, though a Google representative [called it a bit outdated](https://www.seroundtable.com/google-structured-data-markup-helper-32426.html). Whatever tool you use, check its output row by row against the worksheet. A generator doesn't know your Sunday hours.

Here's a template. Replace everything in capitals, delete any line you can't fill accurately, and keep the commas valid.

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "YOUR MOST SPECIFIC TYPE",
  "name": "YOUR BUSINESS NAME",
  "url": "https://YOURDOMAIN.com/",
  "telephone": "+1-XXX-XXX-XXXX",
  "priceRange": "YOUR PRICE RANGE",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "YOUR STREET ADDRESS",
    "addressLocality": "YOUR CITY",
    "addressRegion": "MT",
    "postalCode": "YOUR ZIP CODE",
    "addressCountry": "US"
  },
  "geo": {
    "@type": "GeoCoordinates",
    "latitude": "YOUR LATITUDE, 5+ DECIMALS",
    "longitude": "YOUR LONGITUDE, 5+ DECIMALS"
  },
  "openingHoursSpecification": [
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],
      "opens": "HH:MM",
      "closes": "HH:MM"
    },
    {
      "@type": "OpeningHoursSpecification",
      "dayOfWeek": "Sunday",
      "opens": "00:00",
      "closes": "00:00"
    }
  ],
  "areaServed": ["YOUR TOWN", "NEARBY TOWN"],
  "sameAs": ["YOUR GOOGLE BUSINESS PROFILE URL", "YOUR OTHER PROFILE URL"],
  "hasMap": "YOUR GOOGLE MAPS LINK"
}
</script>
```

Paste it in the head or body of your homepage. With more than one location, paste it on each location page, and give each block its own address, phone and hours. If editing code on your site sounds like a lost afternoon, this is the kind of setup our [SEO and AI search service](/services/seo-gaio/) covers.

## Step 5: What should you leave out of your markup?

Anything a visitor can't see. [Google says](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) not to mark up content that isn't visible to readers. Hours missing from the page? Put them there first.

Skip review stars for your own business, too. [Google recommends](https://developers.google.com/search/docs/appearance/structured-data/local-business) review and aggregateRating markup only for sites that collect reviews about other local businesses. Pages with self-serving reviews aren't eligible for the star feature. We'd leave it out entirely.

Don't plan around LocalBusiness carousels. [Google offers them](https://developers.google.com/search/docs/appearance/structured-data/carousels-beta) only in the European Economic Area, Türkiye and South Africa, so a Montana business can't get one.

And you don't need special markup for AI. [Google says](https://developers.google.com/search/docs/appearance/ai-features) there's no special schema.org markup to add for its generative AI features. Nothing extra to buy or install.

## Step 6: How do you test and publish it without breaking anything?

Use two testers. They check different things. [validator.schema.org launched in beta in May 2021](https://blog.schema.org/2021/05/21/announcing-schema-markup-validator-validator-schema-org-beta/) to replace Google's old Structured Data Testing Tool, and the Google-specific checks moved to the Rich Results Test. So the Rich Results Test tells you whether Google's required and recommended fields are there. The Schema Markup Validator tells you whether the schema.org syntax holds up.

Bing has a check too. [Bing Webmaster Tools](https://blogs.bing.com/webmaster/august-2018/Introducing-JSON-LD-Support-in-Bing-Webmaster-Tools) has validated JSON-LD through its Markup Validator since 2018.

Once it passes, follow [Google's sequence](https://developers.google.com/search/docs/appearance/structured-data/local-business). Check the page with URL Inspection in Search Console, request a recrawl, submit a sitemap, and give it several days for crawling and indexing. Nothing changes the same afternoon.

Then keep it current. When your hours change, change them in the markup and in your Business Profile on the same day. Google's guidance on [temporarily closing a business](https://developers.google.com/search/docs/crawling-indexing/pause-online-business) specifically says to update LocalBusiness structured data with your current hours.

Run this before your schema markup for local business goes live:

- [ ] The @type is the most specific subtype that's true
- [ ] Every value in the markup is visible on the page
- [ ] The Rich Results Test passes
- [ ] validator.schema.org passes
- [ ] URL Inspection is done and a recrawl is requested
- [ ] Hours match in both the markup and your Business Profile

## Does local business schema help you show up in ChatGPT and AI search?

Not as a trick. [Google says](https://developers.google.com/search/docs/appearance/ai-features) structured data isn't required for its AI features, but it's still worth keeping because it helps with rich result eligibility. The bar that matters is simpler. [A page has to be indexed and eligible to show with a snippet](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide) to appear in those features at all.

We don't have a source on how ChatGPT or Bing treat schema in AI answers, so we won't guess.

Treat clean, accurate markup as basic site hygiene, like correct hours on your front door. It won't win AI answers by itself. Our [guide to generative engine optimization](/blog/what-is-generative-engine-optimization/) covers the bigger picture.

Want someone else to write and test it? Book a free call and we'll look at your site together.
