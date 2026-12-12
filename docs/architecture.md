# Kaeribin: technical architecture

## In one sentence

Trips and bookings become cells on a shared space-and-time grid. Kasane finds bookings near each truck's route, and the API checks the rules and sends proposals to dispatchers.

## The grid

Cells use the spatial ID format `{z}/{f}/{x}/{y}_{i}/{t}`, the IPA standard, as implemented by AirBee's `spatial-id` library and the Kasane database. We use **z15 (about 1 km cells)** and **i = 1800 (30-minute slots)**.

| Real thing | Becomes |
|---|---|
| A truck's route home | A corridor of cells, each holding free space and arrival time |
| A booking | A pickup cell, a drop-off cell and a time window |
| Depots, bases, interchanges | Access points, where trucks can stop |
| A road closure | Closed cells |

## Components

```
Dispatcher web (deck.gl) ───┐
Shipper: LINE / web / phone ├─► API (Bun + Hono) ─┬─► PostgreSQL  records: trips, bookings, invoices
Driver mobile web ──────────┘                     ├─► Kasane      cells: corridors, closures, demand
                                                  ├─► Road router (Valhalla / OSRM)
                                                  └─► LLM order parser, LINE / SMS
```

## Matching in 5 steps

1. **Route to corridor:** sample the route every ~200 m and convert each point to a z15 cell.
2. **Detour zone:** Kasane spreads the corridor outward (`falloff_x/y`, radius 5 ≈ 5 km), subtracts closed cells (`difference`), and keeps the closest cells (`filter_values`).
3. **Candidates:** bookings whose pickup and drop-off cells are both in the zone (PostgreSQL).
4. **Rules:**
   - the drop-off comes after the pickup along the route
   - the truck passes within the booking's time window
   - enough free space
   - chilled loads only on chilled trucks
   - added driver minutes within the cap
   - on expressways, pickups only at access points
5. **Assign:** score each match (margin, minus a cost for added minutes, plus a bonus for depot handoffs), assign greedily, then the dispatcher approves and the driver and shipper are notified.

**Feeder runs:** a demand heatmap (`zoom_out` to z13, summed) finds clusters of bookings. Send an idle van only if the pickup fees cover its cost (about ¥15k).

**Disaster mode:** the dispatcher draws a closure, which becomes cells, and matching reruns. Optionally, a drone hop is planned with Dips-Next `wasm_get_drone_route`.

## Key design choices

- **Two databases.** Kasane holds one value per cell per table, so it handles the spatial maths. PostgreSQL holds the records.
- **One Kasane table per trip and one database per carrier,** with Kasane's JWT authentication and permissions.
- **A `GridEngine` interface,** so the cell engine can be swapped: the spatial-id TypeScript library on Day 2, Kasane in production.

## Day 2 plan

- **Build:**
  - map of trips and bookings
  - the matching engine
  - LINE-style booking chat with the order parser
  - the approve flow
  - a "snow closes road" toggle
- **Mock:** routing, GPS, the LINE connection, payments, drones.
- **Data:** 20 return trips, 60 bookings, ~17 depots and bases, 1 closure.
- **Team:**
  1. Map and dispatcher screens
  2. Matching engine
  3. Booking chat and parser
  4. Data and demo

## Open questions

- **Rights to the AirBee code:** only `spatial-id` has an open-source licence.
- **TypeScript library:** confirm which query operations it supports, and check Kasane's query field names against `proto/query.proto`.
- **Router:** it must provide road class and support avoiding areas.
