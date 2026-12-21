# RiderSync — Engineering Case Study

![RiderSync project schematic](../assets/ridersync.svg)

**A real-time group ride coordination MVP for motorcyclists.**

## The problem

A group can split when riders travel at different speeds, take a wrong turn, stop unexpectedly or lose mobile signal. A conventional individual navigation app does not necessarily provide the leader with the group's positions, reported speeds or incident location.

RiderSync brings shared navigation, live telemetry and group safety-related communication into one mobile experience.

## The intended rider experience

- The leader creates a ride with a shared route and agreed group speed threshold.
- Riders join with an invite code and receive the common ride plan.
- During the ride, the leader monitors live rider locations and speeds; a detected speed-rule violation broadcasts a group alert, including to the leader. The current MVP applies a 20% tolerance.
- Any rider who needs help can manually trigger SOS; their reported GPS location and identity are broadcast to connected ride members.
- Hazard reports, shared route updates and group chat support coordination.
- Reconnect handling and background GPS recovery target intermittent mobile connectivity.

This is an MVP, not an automatic crash-detection service, an emergency dispatch platform, or a commercially validated product. An SOS requires a manual action, a usable position and connectivity.

[**Explore the Rider-Sync repository →**](https://github.com/Mohit-Jain-God/Rider-Sync) · [Architecture deep dive](https://github.com/Mohit-Jain-God/Rider-Sync/blob/main/docs/ARCHITECTURE.md)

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
