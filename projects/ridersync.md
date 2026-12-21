# RiderSync — Engineering Case Study

![RiderSync project schematic](../assets/ridersync.svg)

**A real-time group ride coordination and navigation application.**

RiderSync addresses a familiar problem for riders traveling together: keeping track of the group, staying on the same route, and communicating when someone needs help.

[**Explore the Rider-Sync repository →**](https://github.com/Mohit-Jain-God/Rider-Sync)

> The visual above is a project illustration, not an app screenshot.

## What the system does

| Feature | Engineering approach |
| --- | --- |
| Live group tracking | React Native map with real-time STOMP WebSocket location broadcasts |
| Smooth rider movement | Turf.js interpolation between GPS updates |
| Group navigation | Mapbox maps and shared route coordination |
| Safety alerts | One-tap SOS with location; asynchronous speed-limit alerts |
| Background location | Hybrid location transmission and offline queueing |
| Backend performance | Redis caching and deduplication, PostgreSQL persistence |

## System architecture

```mermaid
flowchart LR
 A[React Native rider app] --> B[Spring Boot API]
 A --> C[WebSocket STOMP]
 B --> D[PostgreSQL]
 B --> E[Redis]
 C --> E
 C --> F[Group location and alerts]
 F --> A
 B --> G[Asynchronous safety events]
 G --> F
 A --> H[Mapbox and Turf.js]
```

## Engineering challenges

- Keeping location updates responsive without writing each GPS sample directly to the database.
- Making rider markers move smoothly between location updates.
- Handling background execution and temporary network interruptions.
- Avoiding duplicate safety alerts and coordinating events across group members.
- Communicating location and safety information while respecting privacy.

## Stack

React Native, Expo, Java, Spring Boot, Spring WebSocket/STOMP, Spring Security, PostgreSQL, Redis, Mapbox and Turf.js.

## Project status

An evolving prototype; production readiness, performance at larger scale and end-to-end emergency reliability require further validation. See the [source repository](https://github.com/Mohit-Jain-God/Rider-Sync) for implementation, local setup and security limitations.

[Back to my developer profile](../README.md) · [Connect on LinkedIn](https://linkedin.com/in/mohit-jain-5b7194281)
