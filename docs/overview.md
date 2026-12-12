# Kaeribin: the simple version

*Working name: 帰り便, "the trip home".*

## The problem

A truck delivers goods from Niigata to Kanazawa, then drives home almost empty. On the way it passes a farm in Toyama with 40 boxes of peaches and no cheap way to send them. **The truck has space. The farmer needs space. Nobody connects them.**

- Trucks in Japan run only about **38% full**.
- Asagiri, a regional carrier, drives **44%** of its kilometres home empty.
- **4 in 10** shippers had a load refused or delayed because no truck was available.
- Truck drivers will fall from about **980,000** at the peak to **520,000** by 2030.

## What Kaeribin does

**Carpooling for boxes.** Kaeribin only looks at the **trip home**. The trip out is already full and paid for. On the way back the truck is mostly empty, on a road it drives anyway. Kaeribin fills that space with small loads from farms and small firms along the way. It owns no trucks.

## How it works

### 1. The shipper sends a message

The shipper writes a message, as they would to a person, in LINE or on the web, in Japanese or English:

> "40 boxes of peaches, ready 2pm, Toyama to Niigata"

The app turns the message into a booking with:
- the pickup and drop-off places
- what the load is and how much
- when it's ready and when it must arrive
- whether it must stay cold
- whether it's urgent, like medicine

- **The app reads the booking back.** Nothing is booked until the shipper confirms.
- **If something is missing,** such as a deadline, the app asks for it. It never guesses.

### 2. The app finds a truck heading home

The app checks every truck on its way home. A truck fits if:
- it passes within about 5 km of both the pickup and the drop-off, and reaches the pickup first
- it reaches the pickup after the load is ready, in time to meet the deadline
- it has enough free space, and a fridge if the load needs one
- the detour adds no more than 30 minutes

If no truck fits, the app explains why in plain words, such as "needs chilled truck".

*How the app checks this:* the map is a grid of 1 km squares, and each square has a clock in 30-minute steps. Each truck's route home is a trail of squares. A load is one square and a time.

### 3. A person approves

The app suggests a match, such as "put the peaches on truck T-112". It shows how full the truck will be, how many minutes the stop adds, and the price. The carrier's dispatcher approves it.

### 4. Everyone is told

The driver's list of stops updates. The shipper gets a pickup time.

### Two special cases

- **The load is too far from the route.** A small van collects several nearby loads, such as 6 peach farms, and takes them to a depot by the expressway for the truck. The van only runs if the pickup fees cover its cost. If they don't, the shipper is asked to bring the load to a depot.
- **Snow closes a road.** The app finds new matches that avoid the closed road. Urgent loads like medicine are always passed to the dispatcher, never dropped.

## How the money is split

Normally a full truck trip costs **¥62,000** for 16 pallets, or **¥3,875 per pallet**. For each pallet on a trip home:

| | Per pallet | Share of the normal price |
|---|---|---|
| **The shipper pays** | ¥3,100 | 80%, so 20% cheaper than usual |
| **The carrier gets** | ¥2,325 | 60% |
| Payment fee | about ¥105 | 3.4% of what the shipper pays |
| **Kaeribin keeps** | about ¥670 | what's left |

- **Driver:** gets **¥200 per pallet** as a bonus, paid by the carrier out of its ¥2,325.
- **Smaller loads** pay their share of a pallet. A quarter of a pallet costs about ¥775.
- **Van pickups:** if a van collects the load, the shipper also pays a pickup fee of **¥500–1,200**. The fees pay for the van.
- **Software:** carriers also pay Kaeribin **¥4,500 per truck a month**.

**Why everyone wins:** the carrier earns ¥2,325 on space that would otherwise earn nothing, and the shipper pays 20% less than the normal price.

## Who gets what

| Who | What they get |
|---|---|
| Carriers | Money from trips they already make |
| Drivers | ¥200 for each extra pallet, and no more than 30 extra minutes per trip |
| Farms and small firms | Cheap, regular pickups, booked by message, with tracking |
| Pharmacies and towns | Guaranteed delivery when roads close |

> **Japan isn't short of trucks. It's short of full trucks. Kaeribin fills the trucks Japan already has.**
