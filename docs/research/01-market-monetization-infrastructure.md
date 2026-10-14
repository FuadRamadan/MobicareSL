# 01 — Market, Monetization & Infrastructure Research

_Date: 2026-10-14 · Status: first pass. Figures marked ⚠️ come from third-party sources and need checking before we budget with them._

---

## 1. Executive summary

1. **Map companies make money by charging for API usage, not for the map itself.** Google and Mapbox give a free monthly allowance and then bill per 1,000 requests. HERE and TomTom mostly sell large enterprise and automotive licences. Our model, where businesses pay a small fee to integrate, matches the industry standard.
2. **The base map is cheap today. Accurate local data is where the value is.** OpenStreetMap (OSM), Overture Maps and open-source tile, search and routing software mean we don't have to build map infrastructure from scratch. What nobody has is **correct, verified Sierra Leone street names, addresses and business locations**. That data is what we should sell.
3. **Billing is our biggest edge over Google.** Google and Mapbox bill in USD on international credit cards, which many Sierra Leonean businesses don't have. Prepaid plans in Leones, paid with Orange Money or Africell Money, solve a problem no global provider will bother to solve.
4. **Adoption matters more than the technology.** Ghana's GhanaPostGPS shows a digital address system only works once banks, government services and delivery companies require it. Our go-to-market should start with partnerships, not just an app.
5. **Recommendation:** build on open data plus our own field-verified address layer. Start in Freetown with 2–3 paying pilot customers (delivery/ride-hailing, a bank or microfinance lender, and a utility or health service). Sell the API on prepaid local-currency plans.

---

## 2. How the big map companies make money

| Company | Main revenue model | Who pays | Lesson for us |
|---|---|---|---|
| **Google Maps Platform** | Pay-as-you-go per API call (SKU). Since March 2025 each SKU has its own free monthly cap: ~10,000 calls for "Essentials", 5,000 "Pro", 1,000 "Enterprise". Map Tiles API gets ~100,000. Optional monthly subscription bundles. ⚠️ | Every app or site that embeds maps, search or routes | Usage-based pricing with a generous free tier wins developers. Complicated per-SKU pricing frustrates them, so keep ours simple. |
| **Mapbox** | Usage-based: ~50,000 free web map loads/month, ~100,000 free temporary geocoding requests, then tiered per-1,000 pricing that gets cheaper at volume. Also mobile SDK pricing per monthly active user. ⚠️ | Developers, logistics, media, automotive | Volume discounts reward growth. Pricing per monthly active user suits mobile apps. |
| **HERE Technologies** | Licenses map content and location services. Long-term automotive contracts plus developer SDK subscriptions. | Carmakers, logistics, Amazon, Oracle and others | Big, durable revenue comes from **data licensing to large organisations**, not small API fees. |
| **TomTom** | Location technology licences to carmakers (navigation, driver assistance), plus enterprise API subscriptions for logistics, ride-hailing and government. | Automotive, enterprise, government | Government and fleet contracts are a big market. |
| **what3words / Plus Codes** | what3words licenses a proprietary 3-word address to businesses. Google's Plus Codes are free and open. | Logistics, emergency services, e-commerce | Addressing systems are a product in their own right. Open standards (Plus Codes) are easier to get adopted. |
| **GhanaPostGPS (Ghana)** | Government-backed digital address. API access granted to taxi and courier firms. Required for national ID and by banks. | Government, banks, logistics | Becomes useful **when it is made a requirement**. It was criticised for usability problems and for needing mobile data. |

### Common revenue streams across the industry

1. **Metered API access** (map loads, address search, autocomplete, directions, distance matrix)
2. **Subscriptions / committed-use plans** (predictable monthly fee with a usage allowance)
3. **Enterprise data licensing** (bulk datasets for telcos, utilities, banks, government)
4. **Address verification as a service** (KYC: "does this customer's address exist?", a common product for banks and lenders)
5. **Business listings and promoted places** (a business pays to be verified or featured, as with Google Business Profile ads)
6. **Analytics** (foot traffic, coverage maps, delivery heatmaps)
7. **Custom projects** (field surveys, custom maps for NGOs, councils, election bodies)

---

## 3. Sierra Leone context

- **Existing open data is a good starting point.** OSM has fairly good coverage of Freetown neighbourhoods, roads and buildings. Informal settlement names were added from a 2023 community survey. **Street names are the known gap**, and the OSM community itself lists them as a goal.
- **There is a local mapping community.** OpenStreetMap Sierra Leone is a registered community organisation and has set up 5 YouthMappers university chapters. These are potential partners and recruits for field data collection.
- **The government is digitising.** Freetown City Council digitised its property rate system and reported higher own-source revenue, working with LoGRI on property tax reform. A digital property register is a natural partner for an address layer.
- **There are potential first customers.** Ride-hailing and delivery firms (e.g. Okride, Pokada, SaloneRide), courier and logistics firms (e.g. MANN SL), banks and microfinance lenders (KYC), utilities (electricity and water billing and meter locations), telcos, NGOs, and health and emergency services.
- **Payments.** Orange Money has merchant and web-payment APIs, but they need registration with the local Orange operator and central bank approval. Africell Money has no public developer API, so we would need to contact them directly or go through an aggregator.

---

## 4. A key strategic and legal point: whose data is it?

| Option | Can we do it? | Notes |
|---|---|---|
| Copy or derive data from Google Maps | ❌ **No** | Google's Terms of Service forbid it. It's a legal risk and would kill any commercial product. |
| Fix Google Maps directly (edits, Local Guides) | ✅ but no revenue | Helps citizens, but Google owns the result and we can't sell it. |
| Build on **OpenStreetMap** (ODbL licence) | ✅ | Free to use commercially **with attribution**. **Share-alike rule:** if we publicly use a database *derived* from OSM, we must share it under the same licence. Map images and tiles we produce can be any licence. |
| Build on **Overture Maps** | ✅ | Open data that can be used commercially. Some layers have different licences, so check each one. |
| Our own **field-verified address and business database** | ✅ | **This is our main competitive advantage.** It needs a careful legal setup to keep it separate from OSM-derived data. **Get legal advice on ODbL before launch.** |

**Recommended stance:** contribute basic street-name fixes back to OSM. This builds goodwill and community, and the fixes also improve every app that uses OSM. Then keep our **verified, high-detail layer** private: exact building entrances, gate descriptions, delivery notes, verified business details, house-level addresses and update freshness. Businesses pay for **accuracy, freshness, support and reliability**, not just for the raw names.

---

## 5. Reference infrastructure (how to build it cheaply)

All parts are open source, so we pay only for hosting.

```
 Field app (Android, offline-first) ──► Review & verification dashboard
                │                                  │
                ▼                                  ▼
        PostgreSQL + PostGIS  ◄──── OSM / Overture imports (weekly)
                │
   ┌────────────┼─────────────┬──────────────┐
   ▼            ▼             ▼              ▼
 Vector tiles  Geocoder      Routing        Address codes
 (Planetiler   (Pelias or    (Valhalla      (Plus Codes or our
  → PMTiles)    Photon)       or OSRM)       own short code)
   │            │             │              │
   └────────────┴──── API gateway ───────────┘
                (API keys, rate limits, usage metering, billing)
                         │
         ┌───────────────┼────────────────┐
         ▼               ▼                ▼
   JS map SDK       Android/iOS SDK   Developer portal
   (MapLibre GL)    (MapLibre Native) (docs, keys, prepaid
                                       top-up via mobile money)
```

| Layer | Recommended tool | Why |
|---|---|---|
| Map display | **MapLibre GL** (web and mobile) | Free, open-source Mapbox-compatible renderer. No per-load fees to anyone. |
| Tiles | **Planetiler → PMTiles** on a CDN (e.g. Cloudflare R2) | Sierra Leone fits in a small file. One static file on a CDN costs very little to serve. Protomaps' example: traffic that costs ~$350/month on Google costs under $1 in request fees on Cloudflare (excluding storage and bandwidth). ⚠️ vendor claim |
| Search / geocoding | **Pelias** or **Photon** (lighter alternative: Nominatim) | Handles autocomplete. We add **aliases**: the official name *and* the names locals actually use, e.g. "Lumley Beach Road" / "Aberdeen Road" / landmark names. |
| Routing | **Valhalla** (car, motorbike/okada, walking) | Open-source routing that supports multiple travel modes. |
| Database | **PostgreSQL + PostGIS** | Industry-standard database for location data. |
| Field data collection | **KoboToolbox/ODK** for the pilot, then our own app | Works offline and captures photos and GPS. Proven in humanitarian mapping. |
| API gateway & metering | Kong / Tyk, or a lightweight custom gateway (e.g. Node/Go + Redis) | Issues API keys, enforces quotas and records usage for billing. |
| Billing | Prepaid credit wallet + Orange Money / Africell Money + card (Stripe/Flutterwave) for international clients | Matches how local businesses already pay. |

**Rough starting cost (estimate):** one or two mid-size cloud servers plus CDN storage, roughly **$50–$200/month** to serve all of Sierra Leone at pilot scale. The biggest costs will be **people and field data collection**, not servers.

---

## 6. Suggested business model for us (hypothesis to test)

| Plan | For | What's included | Price idea |
|---|---|---|---|
| **Free / Community** | Students, NGOs, small sites | Map display + limited search, attribution required | Free |
| **Starter** | Small businesses, shops, small delivery firms | Monthly quota of map loads + search + "pin my business" | Small monthly fee in Leones, prepaid |
| **Business** | Ride-hailing, couriers, e-commerce | Higher quotas, routing, distance matrix, address verification, email support | Mid-tier, prepaid or invoiced |
| **Enterprise / Government** | Banks, telcos, utilities, councils | Bulk data licence, KYC address verification, service-level agreement (SLA), custom fieldwork | Annual contract |

**Extra revenue streams:**
- **Verified Business Listing**: businesses pay a small fee to have their location verified and shown with a badge.
- **Address verification per check**: banks and lenders pay per lookup ("Does this address exist? Who verified it and when?").
- **Field survey services**: paid mapping projects for NGOs, councils, election and census bodies.

**Pricing principle:** quote prices in Leones, accept mobile money, and use **prepaid credits**. That way businesses never get a surprise bill and we never carry unpaid debt.

---

## 7. Ideas to make this stronger than "Google but correct"

1. **Name aliases.** Store official names, old names, and common local names together, so a search for any of them finds the place. This is the core fix for "sent to the wrong address".
2. **Landmark-based directions.** "After the Cotton Tree roundabout, blue gate opposite the mosque." This is how people actually give directions in Sierra Leone.
3. **Short digital addresses.** Give every building a short, speakable code (built on Plus Codes, or our own format such as `FT-WE-4821`) that works offline and can be shared by SMS or WhatsApp.
4. **Customers help correct the map.** Delivery drivers and partner apps report wrong pins through the SDK. We verify the reports and the map gets better over time.
5. **USSD / SMS lookup** for people without smartphones or data, a gap that GhanaPostGPS was criticised for.
6. **Freshness timestamps.** Every address shows "verified on [date] by [field agent]". Banks value this kind of audit trail.
7. **Emergency layer.** Free access for ambulance, fire and police services. This builds public goodwill and government support.

---

## 8. Risks & how to handle them

| Risk | Likelihood | Mitigation |
|---|---|---|
| Google fixes Sierra Leone data itself | Medium | Compete on local billing, verified addresses, landmark directions, support and offline/USSD access, none of which Google offers locally. |
| Government launches its own national address system | Medium | **Partner, don't compete.** Offer to be its technology or data supplier, which is how Ghana's system was built (by a private firm, Vokacom). |
| High cost of field data collection | High | Start in one city area at a time. Use YouthMappers and students. Get pilot customers to co-fund. Let delivery partners report corrections. |
| Licence mistakes with OSM data | Medium | Legal review of ODbL. Keep a clean separation between our own data and OSM-derived data. |
| Mobile money API access delays | Medium | Start with manual top-ups (pay → we credit the account), then automate. Consider a payment aggregator. |
| Low adoption | High | Sign paying pilot customers before building too much. Integrate with banks and delivery apps first. |

---

## 9. Proposed roadmap

| Phase | Duration (est.) | Outcome |
|---|---|---|
| **0. Validate** | 4–6 weeks | Interview 15–20 businesses (delivery, banks, utilities). Sign 2–3 letters of intent. Confirm willingness to pay and price range. |
| **1. Pilot data** | 2–3 months | Map and verify streets and addresses in 1–2 Freetown areas (e.g. Central / Aberdeen–Lumley). Field app + review dashboard. |
| **2. MVP API** | Parallel, 2–3 months | Tiles + search with aliases + simple routing + API keys + prepaid wallet. Web and Android SDK. |
| **3. Paid pilots** | 3 months | 2–3 paying customers live. Measure fewer failed deliveries and less time to reach customers. |
| **4. Scale** | 6–12 months | All of Freetown, then Bo, Kenema and Makeni. Enterprise and government deals. Address verification product. |

---

## 10. Name ideas (to brainstorm with the team)

| Name | Meaning / angle | Notes |
|---|---|---|
| **Usai** | Krio for "where" ("Usai yu dey?") | Short, local and memorable. My top pick. |
| **SaloneMaps** | Straightforward, national | Clear, but generic and harder to trademark. |
| **Pin Salone** | "Pin" = drop a location | Action-oriented. Works as a verb ("Pin Salone me"). |
| **Landmak** | Krio-style spelling of "landmark" | Fits the landmark-directions feature. |
| **Ples** | Krio for "place" | Very short and brandable. |
| **Kontri Map** | "Kontri" = country/home | Warm, local feel. |

Before choosing: check domain availability (.com, .sl), trademarks in Sierra Leone, and social handles, and test pronunciation with users outside Freetown.

---

## 11. Open questions for the team

1. **Who is our first paying customer type?** Delivery/ride-hailing, banks, or utilities. This decides what we build first.
2. Do we have contacts at Freetown City Council, the Ministry of Lands, Statistics Sierra Leone, or Orange / Africell?
3. Budget and team: how many developers and field agents can we start with?
4. Should this project live in this repository (`MobicareSL`) or a new dedicated one? I recommend a new repository once we choose the name.
5. Is there a link to Mobicare (health and emergency access)? That could be a strong first use case.

---

## Sources

- Google Maps Platform pricing (third-party summaries, verify on Google's page): [Woosmap – Is Google Maps API free in 2026](https://www.woosmap.com/blog/is-google-maps-api-free), [Woosmap – pricing breakdown](https://www.woosmap.com/blog/google-maps-api-pricing-breakdown), [StoreRocket](https://storerocket.io/learn/google-maps-api-pricing), [Open Places API](https://openplacesapi.com/blog/google-places-api-pricing)
- Mapbox pricing (third-party): [Woosmap – Mapbox pricing](https://www.woosmap.com/blog/mapbox-pricing), [StoreRocket – Mapbox free](https://storerocket.io/learn/how-to-use-mapbox-api-free), [agentdeals.dev](https://agentdeals.dev/vendor/mapbox)
- HERE & TomTom: [451 Research – HERE](https://go.451research.com/HERE-Technologies-drives-location-applications-IoT-and-Automotive.html), [TomTom corporate](https://corporate.tomtom.com/static-files/f3657b27-4635-4e4e-9f26-c3c9237483f9), [growthsharematrix – TomTom](https://growthsharematrix.com/blogs/how-it-works/tomtom), [Wikipedia – TomTom](https://wikipedia.com/wiki/TomTom)
- Ghana addressing: [Quartz](https://qz.com/africa/1117329/ghanas-ghanapostgps-joins-snoocode-what3words-in-digital-address-systems), [ITU WSIS](https://itu.int/net4/wsis/stocktaking/Prizes/2025/Details/15743937208751632), [GhanaWeb critique](https://www.ghanaweb.com/GhanaHomePage/NewsArchive/FEATURE-The-GhanaPostGPS-App-doesn-t-solve-Ghana-s-addressing-problems-593424?audio=1), [Envisioning](https://www.envisioning.com/research/polis/africa__ghana-digital-address-system)
- Sierra Leone mapping: [OSM Wiki – Freetown](https://wiki.openstreetmap.org/wiki/Freetown), [OSM Wiki – Sierra Leone](https://wiki.openstreetmap.org/wiki/Sierra_Leone), [OSM Sierra Leone](https://sites.google.com/view/osmsl)
- Freetown City Council: [Town Hall June 2025](https://fcc.gov.sl/wp-content/uploads/2025/07/Freetown-City-Council-Town-Hall_260625-2.pdf), [LoGRI property tax reform](https://logri.org/project/freetown-city-property-tax-reform/)
- Open infrastructure: [Protomaps – serverless maps](https://protomaps.com/blog/serverless-maps-now-open-source), [Protomaps – free tier](https://protomaps.com/blog/free-tier-maps/), [Overture Maps announcement](https://tagteam.harvard.edu/hub_feeds/4421/feed_items/6170790)
- Payments: [Orange Money Web Payment API](https://developer.orange.com/apis/om-webpay), [Orange Money Business API](https://developer.orange.com/apis/orange-money-business-api-discover), [CartDNA – Sierra Leone](https://cartdna.com/en/shopify-payment-guide/africa/sierra-leone)
- Local companies: [Okride](https://village.ai/company/okride), [Pokada](https://vc4a.com/ventures/pokada/), [SaloneRide](https://vc4a.com/ventures/saloneride/), [MANN SL](https://fambul.com/directory/mannsllimited)
