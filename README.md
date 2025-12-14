# Festival Compass

**Find your friends at festivals - even without cell service.**

A mobile + smartwatch app that uses Bluetooth mesh networking to help festivalgoers locate their friends when cell towers are overloaded.

## The Problem

At festivals with 50k-100k+ people:
- Cell towers are overloaded - messages arrive hours late
- GPS variance compounds (33+ feet between two phones)
- Phone is buried under layers, unusable with gloves
- Loud environments make calls impossible
- People get disoriented in similar-looking areas

## Our Solution

Festival Compass creates a peer-to-peer mesh network between all app users. Your location propagates through the crowd like ripples in a pond - no cell service required.

### Key Features

- **Haptic Compass** - Smartwatch vibrates direction to friends
- **Pulse Network** - Bluetooth mesh works without cell service
- **30-Second Setup** - Scan QR to join squad, no accounts needed
- **Marco Polo** - Call & response pings through the crowd
- **Drunk Mode** - Simplified UI for altered states

## Tech Stack

- **Frontend**: Expo (React Native)
- **Backend**: Convex
- **Auth**: Clerk (optional, anonymous mode available)
- **Mesh**: Bluetooth LE + custom protocol
- **Watch**: Native SwiftUI (watchOS) + Kotlin (Wear OS)

## Market Context

- **Totem Compass**: $69 hardware device, 4 friends max, no messaging
- **Crowd Compass**: $200 hardware, better range, expensive
- **Find My Friends**: Useless when towers overloaded

**Our edge**: Free app, unlimited friends, works on existing devices, smartwatch-first design.

## Status

In development - see [Issues](https://github.com/jeystaats/festival-compass/issues) for roadmap.
