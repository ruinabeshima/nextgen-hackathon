# CLAUDE.md

Guidance for Claude Code and the team when implementing **Kaeribin** (working name, 帰り便 "the trip home"), our NextGen Hackacase 2026 Case 03 startup.

Read these first:
- [docs/overview.md](docs/overview.md): what the product is, in plain words
- [docs/business.md](docs/business.md): the problem, business model and numbers
- [docs/architecture.md](docs/architecture.md): the technical design
- [Case03.pdf](Case03.pdf): the case (logistics; Kitamae Mobility Ventures)

If the code changes a decision recorded in those docs, **update the doc in the same commit**.

---

## 1. Project status and goal

- **Status (2026-12-12):** docs only, no code yet. Fill in the Commands section once the scaffolding lands.
- **Day 2 goal:** a *functional prototype*. The case rules say it must show a clear customer problem, meaningful working functionality, and a primary user journey tied to the business model. **Static mock-ups are not enough.** Simulated data and mock integrations are fine if the core journey works.
- Optimise for **a demo that works reliably** over completeness. Every external dependency (routing, LLM, LINE, GPS, Kasane) sits behind an interface with an offline fallback.

## 2. The primary user journey (must work end to end)

1. **Problem:** the dispatcher map shows return trips coloured by free space, with fill bars mostly empty.
2. **Booking:** a shipper types free text in a LINE-style chat, e.g. "40 boxes of peaches, ready 2pm, Toyama to Niigata". The order parser turns it into a structured booking, the shipper confirms, and a booking cell appears on the map.
3. **Match:** run matching. Proposals show which booking goes on which trip, fill % before and after, added minutes, price and driver bonus.
4. **Approve:** the dispatcher approves. The driver's stop list updates and the shipper sees a pickup time.
5. **Disruption:** toggle "snow closes road". Matching reruns, a priority (medical) booking is flagged, and optionally a drone hop is drawn.

Acceptance check for the demo: steps 1–5 run from a fresh `bun install` + data generation, **with no network access** (fallbacks on), in under 3 minutes.

## 3. Repository layout (planned)

```
apps/web          React + Vite + deck.gl: dispatcher map, shipper chat, driver view
apps/api          Bun + Hono API
packages/shared   types, zod schemas, constants (single source of truth for numbers)
packages/grid     GridEngine: cell maths (spatial-id TS now, Kasane adapter later)
packages/match    matching pipeline, feeder planning, pricing
data/             generated simulated data (JSON), committed for a reproducible demo
scripts/          data generator and other one-off tools
docs/             overview, business, architecture
```

## 4. Tech stack and conventions

- **Runtime and tooling:** Bun (runtime, package manager, workspaces, `bun test`). TypeScript in `strict` mode, ESM only. In ESM never use `__dirname`; derive paths from `import.meta.url`.
- **API:** Hono. Validate every request body with zod schemas from `packages/shared`.
- **Web:** React + Vite + **deck.gl** (the same rendering approach as AirBee's Madori/Senri), over a MapLibre base map using GSI or OSM tiles.
- **Lint and format:** Biome (as in the AirBee repos).
- **Data store on Day 2:** in-memory repositories seeded from `data/*.json`, behind repository interfaces. PostgreSQL + Prisma come later; don't add them on Day 2 unless everything else works.
- **Determinism:** matching and data generation must be deterministic. Use a fixed random seed, stable sorts, and break ties by id, so the demo looks the same every run.
- **Money:** integer yen. Round only at the final display or invoice step.
- **Time:** store as ISO strings in UTC; display in JST (Asia/Tokyo).
- **Git:** this is a hackathon repo, so **commit directly to `main`** (team preference, no feature branches). Never commit secrets or `.env`. Don't commit `.DS_Store`.

## 5. Domain constants (single source of truth)

Put these in `packages/shared/src/constants.ts`. Each one gets a comment citing **(Case Exh. N)** or **(Assumption)**. `docs/business.md` uses the same numbers, so if you change a value, update the doc too.

| Constant | Value | Source |
|---|---|---|
| `CELL_ZOOM` | 15 (cells about 1 km across at 37°N) | Design |
| `HEATMAP_ZOOM` | 13 (about 3.9 km) | Design |
| `TIME_SLOT_SECONDS` | 1800 (30 minutes) | Design |
| `TRUCK_PALLETS` | 16 | Assumption |
| `STANDARD_TRIP_RATE` | ¥62,000 | Case Exh. 7 |
| `STANDARD_TRIP_COST` | ¥58,500 | Case Exh. 7 |
| `STANDARD_RATE_PER_PALLET` | 62,000 / 16 = ¥3,875 | Derived |
| `CARRIER_PAYOUT_SHARE` | 0.60 (inside the 0.50–0.70 offer) | Case Exh. 10 |
| `SHIPPER_PRICE_SHARE` | 0.80 | Assumption |
| `PAYMENT_FEE` | 0.034 | Case Exh. 8 (3.2–3.6%) |
| `DRIVER_BONUS_PER_PALLET` | ¥200, carrier-funded, configurable | Assumption |
| `ADDED_MINUTES_CAP_PER_TRIP` | 30, configurable per carrier | Assumption (agree with the union) |
| `DETOUR_RADIUS_CELLS` | 5 (about 5 km) | Design, tunable |
| `DETOUR_MIN_SCORE` | 40 (out of 100) | Design, tunable |
| `FEEDER_RUN_COST` | ¥15,000 (half-day) | Assumption (half the ¥28–32k day rate in Case Exh. 7) |
| `PICKUP_FEE_RANGE` | ¥500–1,200 per pickup | Case Exh. 3 |
| `BASELINE_RETURN_LOAD` | 0.27 | Case Exh. 5 |
| `SUBSCRIPTION_PER_VEHICLE_MONTH` | ¥4,500 | Assumption (benchmark ¥2–6k, Case Exh. 7) |

**Pricing rules:**
- **Booking price to the shipper** = `pallets × STANDARD_RATE_PER_PALLET × SHIPPER_PRICE_SHARE`, plus a pickup fee when a feeder run collects the load. Loads smaller than a pallet are priced by their pallet fraction (Assumption).
- **Carrier payout** = `pallets × STANDARD_RATE_PER_PALLET × CARRIER_PAYOUT_SHARE`.
- **Kaeribin margin** = shipper price − carrier payout − payment fee. A test must check the per-pallet figures: ¥3,100 shipper price, ¥2,325 carrier payout, about ¥670 margin.

## 6. Matching rules

Implement these in `packages/match`, as described in `docs/architecture.md` §5.

**Pipeline, run per return trip:**
1. **Corridor:** route polyline → sample every ~200 m → z15 cells. Keep the arrival time (minutes after departure) for each corridor cell.
2. **Detour zone:** spread the corridor outward by `DETOUR_RADIUS_CELLS` with a linear falloff from 100 to 0. Subtract closed cells, then keep cells with score ≥ `DETOUR_MIN_SCORE`.
3. **Candidates:** open bookings whose pickup cell **and** drop-off cell are both in the zone.

**Hard constraints.** Reject a candidate if any of these fail, and record the reason for the UI:
- **Direction:** the arrival time at the drop-off's nearest corridor cell is after the arrival time at the pickup's.
- **Time window:** the truck passes the pickup between the booking's `readyFrom` and `deadline`.
- **Space:** the trip's remaining free pallets are at least the booking's size.
- **Chilled:** a chilled booking needs a chilled vehicle.
- **Driver time:** added minutes stay within the trip's cap and the driver's remaining hours.
- **Closures:** neither the pickup nor the drop-off is in a closed cell, and the trip's corridor doesn't cross a closure. If it does, flag the trip for rerouting.
- **Access:** on expressway stretches, pickups are allowed only at access points (depots, Hakusan bases, cells next to interchanges).

**Scoring and assignment:**
- `score = margin − MINUTE_COST × addedMinutes + DEPOT_HANDOFF_BONUS`. Handoffs at a depot the truck passes anyway add zero minutes, so they rank first.
- Assign greedily by score for each trip, reducing free pallets as you go. Ties break by booking id. No optimiser on Day 2.

**Feeder runs:**
- Build the demand heatmap (open bookings per cell, zoomed out to `HEATMAP_ZOOM`) and subtract every trip's detour zone.
- For a cluster with enough bookings, plan a nearest-neighbour tour with an idle van, ending at the access point closest to a trunk route.
- **Only create the run if the summed pickup fees ≥ `FEEDER_RUN_COST`.** Otherwise suggest depot drop-off.

**Priority bookings** (medical) are never silently dropped. If they can't be matched, or they sit in a closed area, they're escalated to the dispatcher.

## 7. GridEngine: all cell work goes through it

```ts
type CellKey = string; // "z/f/x/y", or "z/f/x/y_i/t" when it has a time slot

interface GridEngine {
  cellForPoint(lat: number, lon: number, z: number): CellKey;
  cellsForRoute(polyline: LatLon[], z: number, stepMeters?: number): CellKey[];
  detourZone(corridor: CellKey[], opts: { radius: number; minScore: number; exclude: Set<CellKey> }): Map<CellKey, number>;
  demandHeatmap(cells: CellKey[], zoomOutTo: number): Map<CellKey, number>;
  cellCenter(key: CellKey): LatLon; // for rendering
}
```

**Implementations:**
- **`SpatialIdTsEngine`** (Day 2): in-process. Uses AirBee's `spatial-id` TypeScript library: `Coordinate.create(lat, lon, alt).singleId(z)`, plus the query helpers `falloffX/Y`, `merge`, `zoomOutFxy`, `filterValues` and `toMap`.
  - Check whether the package `@airbee-project/spatial-id` is on npm or needs installing from the repo.
  - If an overlap or subtraction operation is missing, use plain `Set` operations on cell keys.
- **Fallback if the library can't be installed:** spatial ID `x`/`y` follow the standard XYZ (Web Mercator) tile indices at zoom `z`, with `f = 0` at ground level. Implement the tile formula directly, and **add a unit test that compares it with the library's output** for a known coordinate once the library is available.
- **`KasaneEngine`** (stretch goal): calls Kasane over gRPC (`QueryService.Execute`). Notes:
  - Run it with `cp .env.example .env && cargo run --release` (port 5172). Change `ROOT_PASSWORD` and `JWT_SECRET` from their defaults.
  - Kasane stores **one value per cell per table**, so use one table per trip and per attribute (corridor, eta, free), one database per carrier, and a `shared` database for `closures`, `access_points` and `demand_z15`.
  - Falloff works on the `x`/`y`/`f` axes only, not on time. Check time windows in application code using the arrival-time layer.
  - The query JSON looks like the example in `docs/architecture.md` §5. **Check the field names against `proto/query.proto` before relying on them.**
  - Only the API talks to Kasane. Never expose it to the browser.

Never hand-write tile or cell maths outside `packages/grid`.

## 8. External services: interfaces and offline fallbacks

| Interface | Day 2 implementation | Fallback / later |
|---|---|---|
| `Router` | Straight line × 1.3 at 60 km/h, or precomputed polylines in `data/` | Valhalla (truck costing, avoid areas) or OSRM |
| `OrderParser` | Claude API (section 9) | `MockOrderParser`: deterministic regex/keyword parser for the demo scripts. Used automatically when no credentials or no network. |
| `Notifier` | In-app toasts and an on-screen message log | LINE Messaging API, SMS |
| `Tracker` | Simulated movement along route polylines | Browser Geolocation on the driver view (on shift only) |
| `Geocoder` | A lookup table of demo addresses in `data/` | A Japanese geocoder, e.g. the GSI address search API (check its terms) |
| `DroneRouter` (optional) | Draw a straight-line hop | AirBee Dips-Next `wasm_get_drone_route(zoom, "lat/lon/height", "lat/lon/height", banList)`. Returns `{z,f,x,y}[]`. Compiled Wasm only, no source. |

## 9. Order parser (Claude API)

The parser turns free text from LINE, phone notes or the web into a `BookingDraft`. It **never creates a booking on its own**: the shipper must confirm the read-back first.

- **SDK:** `@anthropic-ai/sdk`. **Model:** `claude-opus-5-5`.
- **Structured output:** use `client.messages.parse()` with a zod schema:
  ```ts
  import Anthropic from "@anthropic-ai/sdk";
  import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
  import { BookingDraftSchema } from "@kaeribin/shared";

  const client = new Anthropic(); // credentials from the environment, never hardcoded
  const response = await client.messages.parse({
    model: "claude-opus-5-5",
    max_tokens: 16000,
    system: ORDER_PARSER_SYSTEM_PROMPT, // stable text only (keeps prompt caching effective)
    messages: [{ role: "user", content: `Today is ${todayJst}.\n\nOrder:\n${rawText}` }],
    output_config: { format: zodOutputFormat(BookingDraftSchema), effort: "low" },
  });
  if (response.stop_reason === "refusal") { /* route to a human; don't retry blindly */ }
  const draft = response.parsed_output; // can be null: guard it
  ```
- **Things to get right:**
  - Don't send `temperature`, `budget_tokens`, `thinking: {type: "disabled"}` or a forced `tool_choice`; current models reject them.
  - Set `effort` explicitly. `low` suits this extraction task; raise it only if a measured quality problem appears.
  - Use the SDK's types and its typed error classes (e.g. `Anthropic.RateLimitError`) rather than redefining them. The SDK already retries, so don't add a retry loop.
- **Refusal fallback:** server-side fallback (`betas: ["server-side-fallback-2026-07-01"]`, `fallbacks: "default"`) is recommended for `claude-opus-5-5`. It needs the `client.beta.messages.*` namespace. Enable it once you've confirmed the installed SDK supports structured output on that path; don't guess the API. Without it, a `refusal` sends the order to a human.
- **`BookingDraftSchema` fields:**
  - `pickupAddress`, `destination`, `itemDescription`, `quantity`, `unit` (boxes / pallets / kg), `weightKg`, `readyFrom`, `deadline`, `chilled`, `priority` (normal / medical), `contactName`, `contactPhone`
  - plus `missingFields: string[]`
  - Unknown values are `null`; the parser must not invent them.
  - If `missingFields` isn't empty, the chat asks a follow-up question instead of booking.
- **Language:** input may be Japanese or English. Resolve relative dates ("tomorrow 2pm") against the `Today is …` line, in JST.
- **Authentication for local development:**
  ```bash
  ant auth login   # or set ANTHROPIC_API_KEY
  ```
  Keep `.env` out of git.
- **Tests never call the real API.** Test against `MockOrderParser`, or inject a fake client.

## 10. Simulated data

Generate it with `scripts/generate-data.ts` (fixed seed) and commit the output to `data/`. Coordinates are approximate city centres:

| Place | Lat, Lon |
|---|---|
| Kanazawa | 36.561, 136.656 |
| Toyama | 36.695, 137.211 |
| Uozu | 36.827, 137.409 |
| Itoigawa | 37.039, 137.862 |
| Joetsu | 37.148, 138.236 |
| Nagaoka | 37.446, 138.851 |
| Niigata | 37.916, 139.036 |
| Anamizu (Noto) | 37.231, 136.907 |
| Wajima (Noto) | 37.390, 136.899 |

**Files:**
- **`depots.json`:** 7 Asagiri cross-docks along the corridor.
- **`bases.json`:** about 10 Hakusan bases. Some are within 15 km of a depot (Case: 11 of 22).
- **`trips.json`:** 20 return trips heading from Kanazawa/Toyama toward Nagaoka/Niigata.
  - Departures between 13:00 and 17:00 JST.
  - 16-pallet trucks at 10–40% load.
  - 3 chilled trucks.
- **`bookings.json`:** 60 bookings.
  - About 25 Toyama farm bookings, some 20–30 km off the route (feeder-run material).
  - About 20 small manufacturers along the route.
  - 5 chilled medical loads (Kanazawa/Noto).
  - About 10 miscellaneous.
  - Sizes 0.1–2 pallets, with realistic ready-from times and deadlines.
- **`closures.json`:** the coast road north of Anamizu (the case's opening scene) and one expressway stretch.

**Scripted demo case:** include trip `T-112` (Kanazawa → Niigata, 15:00, about 27% full) with two bookings:
- a parts maker in Uozu (2 pallets to Nagaoka)
- the Toyama peach cluster (6 farms, consolidated into 1 pallet at a base near the expressway)

After matching, T-112 should be about **45% full** with about **30 added minutes**. A snapshot test locks this in.

## 11. Testing

`bun test` must cover:

- **Pricing:**
  - the per-pallet numbers (¥3,875 standard rate, ¥3,100 shipper price, ¥2,325 carrier payout, about ¥670 margin after the payment fee)
  - small-lot pricing by pallet fraction
- **Matching:**
  - each hard constraint, with one rejecting case and one accepting case
  - greedy assignment respects free pallets
  - determinism: the same input gives the same output
- **Grid:**
  - a known coordinate gives the expected cell
  - route sampling has no gaps between consecutive cells
  - the detour-zone radius and score decay behave as expected
  - closures are subtracted
- **Feeder runs:** a run is created only when fees cover `FEEDER_RUN_COST`.
- **Demo scenario:** a snapshot of the T-112 result.
- **Order parser:** schema validation, handling of missing fields, and that `MockOrderParser` parses every scripted demo message.

## 12. Commands

*Planned. Replace with the real ones once they exist.*

```bash
bun install
bun run data:generate   # writes data/*.json from scripts/generate-data.ts (fixed seed)
bun run dev             # runs apps/api and apps/web together
bun test
bun run check           # Biome lint + format
```

## 13. AirBee dependencies and rights

| Repo (github.com/AirBee-Project) | What it is | Licence |
|---|---|---|
| `spatial-id` / `spatial-id-ts` | Spatial ID types, geometry → cells, query operations (Rust and TypeScript) | `spatial-id`: BSD-3-Clause-Clear; `spatial-id-ts`: none |
| `Kasane` | Spatio-temporal cell database (Rust, gRPC/grpc-web, LMDB, JWT) | none |
| `Dips-Next` | Drone route search (compiled Wasm) + Cesium UI | none |
| `Madori` / `Senri` | deck.gl spatial ID visualiser (map.airbee.jp) | none |
| `Nazori`, `PLATEAU-*-Inserter`, `RiskMap-*` | CityGML/PLATEAU → cells; drone risk maps | none |

**Rules:**
- **Don't copy code from the unlicensed repos into this repo** until the team confirms it has the rights. Depend on them, or reimplement.
- **If you vendor `spatial-id`,** keep its licence notice.
- **Say in the pitch and in `README`** which parts were pre-existing and which were built during the hackathon.

## 14. Guardrails

- **Scope:** don't build a road routing engine, owned-fleet or vehicle-purchase features, or passenger mobility (out of Kitamae's scope). Drones are only an optional route drawing in disaster mode.
- **Data and secrets:**
  - No real personal data, only simulated shippers and drivers.
  - Driver location is shown only for drivers on shift.
  - No API keys or secrets in code or commits.
- **Consistency:** keep numbers consistent with `docs/business.md`, and keep design decisions consistent with `docs/architecture.md`.
- **Error messages:** user-facing errors in the demo must be plain language. A rejected match shows its reason, e.g. "needs chilled truck" or "would add 42 min (cap 30)".
