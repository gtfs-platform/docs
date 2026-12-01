# Product

## Goal

A mobile app for public transit in Polish cities: timetables, live departures and journey planning, in the spirit of apps like Jakdojade.
It is built first for its author's own daily use. Publishing it to Google Play is possible later, but not planned.

The app is planned from what the user does with it, not from what the backend already offers.

## Cities

The app starts with Łódź alone. Later the user picks the city, and everything they see comes from that city.
The next city is Lublin.

Which cities publish timetables and live data, where from and under what license is in [`cities.md`](cities.md).

## Initial Plan

The releases below are the starting plan, delivered in order.
Each item becomes a Feature issue in this repository, saying what the user can do and why, with "done when" criteria; the plan changes as the app is used.

### Release 1: Łódź timetables

- **Stop search** — find a stop by name, or see the stops nearby.
- **Live departures from a stop** — the next departures from now, each showing whether it is on time, late, early or cancelled.
- **Timetable for a date** — the full timetable of a stop for a chosen day.
- **Line route** — the stops of a line in both directions, each leading to its timetable.

### Release 2: another city

- **City selection** — pick the city; stops, lines and departures come from that city only. Lublin is added.

### Release 3: journey planning and service alerts

- **Journey planning** — from A to B, leaving or arriving at a chosen time, with transfers and walking between stops, taking live delays into account.
- **Service alerts** — disruptions announced by the operator (works, diversions) shown at the stops, lines and journeys they affect.

### Release 4: user account

- **User account** — sign in to keep personal settings across devices.
- **Favourite stops** — mark stops as favourite and see the departures from all of them on one screen.
- **Alert subscriptions** — choose lines or stops and get a push notification when an alert concerns them.

### Later

- **Map** — a journey and its stops on a map; possibly live vehicle positions.
- **Bikes and scooters** — if the city publishes the data.

## Product Decisions

- Everything except personal features works without an account. An account adds favourites and alert subscriptions.
- Sign-in uses an existing account, such as Google; the app has no passwords of its own.
- The app speaks Polish and English.
- Where a city publishes no live data, or its live feed is down, the app shows the timetable and marks the times as scheduled, not live.
- Urban transit only: trams, buses and trolleybuses.
- Android only.

## Out of Scope

- Tickets: payment and legal requirements are not worth it for a personal app.
- Rail, metro and ferries.
- Replacing the source of a city whose open feed stops being published.
