# Festival Compass - Master Development Prompt

## App Overview

**Festival Compass** is a mobile + smartwatch app that helps festivalgoers find their friends when cell service fails. Using Bluetooth mesh networking, your location propagates through the crowd - no towers needed.

**Tagline**: "Find your friends when nothing else works."

---

## Why This Will Win

### Market Gap Analysis

| Competitor | Type | Price | Limitation |
|------------|------|-------|------------|
| **Totem Compass** | Hardware | $69 | Only 4 friends, no messaging |
| **Crowd Compass** | Hardware | $200 | Expensive, requires purchase |
| **Find My Friends** | App | Free | Useless when towers overloaded |
| **Life360** | App | Free | Requires constant data |
| **Festival Apps** | App | Free | Basic features, need connectivity |

**Our Edge:**
- FREE app (no hardware purchase)
- Works on devices people ALREADY have
- Unlimited group size
- Smartwatch-first design
- Works without ANY cell service

### Viral Success Proof (Totem)
- 125+ million organic views
- $1.5M+ sales in first year
- Viral video every 13 days
- Proves MASSIVE demand for this exact solution

---

## The Festival Problem

### Technical Challenges
1. **Cell towers overloaded** - 50k-100k phones in one square mile
2. **GPS variance compounds** - Two phones can show 33+ feet difference
3. **Battery drain** - Multi-day festivals, constant GPS kills battery
4. **Indoor/covered areas** - Stages with roofs block GPS
5. **No WiFi fallback** - Festival WiFi equally overwhelmed

### Human Challenges
1. **Phone inaccessible** - Buried in bag/pocket, hands full
2. **Loud environment** - Can't call or hear
3. **Altered states** - Users may be impaired, need simple UI
4. **Disorientation** - Similar-looking areas, hard to describe location
5. **Meeting point chaos** - "By the big art" isn't specific

---

## Tech Stack

```
Framework: Expo (React Native) with Expo Router
Backend: Convex (real-time sync when connected)
Auth: Clerk (optional - anonymous squad mode)
Mesh: Bluetooth LE with custom protocol
Maps: MapLibre GL + offline festival maps
State: Zustand
Styling: NativeWind
Watch: Native SwiftUI (watchOS) + Kotlin Compose (Wear OS)
```

---

## Core Features (MVP)

### 1. Pulse Network - Bluetooth Mesh

**Works without cell service. This is the killer feature.**

```typescript
// Every device becomes a relay node
// Location propagates through the mesh like ripples

interface MeshPacket {
  senderId: string;
  latitude: number;
  longitude: number;
  timestamp: number;
  batteryLevel: number;
  status: Status;
  hopCount: number;  // Prevents infinite relay
  ttl: number;       // Time to live
}

// Packet flow:
// You → Nearby stranger's phone → Their friend → ... → Your friend
// Range: ~100m direct, but chains indefinitely through crowd
```

**Technical Approach:**
- Bluetooth LE advertising + scanning
- Custom service UUID for Festival Compass
- Packet relay with hop limiting (max 10 hops)
- Deduplication via packet ID
- Battery-adaptive broadcast frequency

### 2. Haptic Compass - Smartwatch Direction

**Feel your friends. No screen needed.**

```swift
// watchOS haptic patterns
enum DirectionHaptic {
    case ahead      // Single pulse
    case slightLeft // Double pulse left-weighted
    case left       // Triple pulse left
    case behind     // Long pulse
    case close      // Continuous gentle buzz (within 20m)
    case found      // Celebration burst
}

func vibrateDirection(bearing: Double, distance: Double) {
    if distance < 20 {
        playHaptic(.close)
    } else {
        let direction = bearingToDirection(bearing)
        playHaptic(direction)
    }
}
```

**Watch Features:**
- Directional arrow pointing to selected friend
- Distance indicator
- Battery-efficient (updates every 5 seconds)
- Works with screen off (haptic only mode)

### 3. Squad Sync - 30-Second Onboarding

**No accounts. No phone numbers. Just scan.**

```typescript
// Squad creation flow
1. Leader taps "Create Squad"
2. App generates:
   - Squad ID (6 alphanumeric)
   - Encryption key (for private mesh)
   - QR code encoding both
3. Members scan QR
4. Done. Squad active for festival duration.

// No server required for squad formation
// QR contains all needed crypto keys
// Works completely offline via BLE
```

### 4. Marco Polo - Call & Response

**"Are you there?" without words.**

```typescript
interface MarcoPoloState {
  marcoSentAt: number | null;
  responses: Map<UserId, {
    respondedAt: number;
    distance: number;
    bearing: number;
  }>;
}

// Flow:
// 1. You send "Marco" (one tap)
// 2. Squad members get haptic buzz + screen flash
// 3. They tap "Polo" to respond
// 4. You see: who responded, direction, distance
// 5. Non-responders flagged: "No response in 5 min"
```

### 5. Beacon Drop - Share Location

**"I'm HERE. Come to me."**

```typescript
interface Beacon {
  droppedBy: UserId;
  latitude: number;
  longitude: number;
  timestamp: number;
  label?: string;  // "Good spot at Main Stage"
  expiresAt: number;  // Auto-expire after 30 min
}

// One button. Drops beacon at current location.
// Propagates through mesh to entire squad.
```

### 6. Drunk Mode - Simplified UI

**Works when you're 6 drinks deep.**

```typescript
// Drunk mode UI:
// - GIANT directional arrow (full screen)
// - One color per friend
// - Distance in "close/medium/far"
// - Single tap actions only
// - High contrast, large text
// - No maps, no complexity

// Auto-suggest after midnight
// Or manual activation
```

---

## Database Schema (Convex)

Used for sync when connectivity available, but app works without it.

```typescript
// schema.ts

// Users (optional - can be anonymous)
users: defineTable({
  clerkId: v.optional(v.string()),
  deviceId: v.string(),  // Anonymous fallback
  displayName: v.string(),
  avatarColor: v.string(),
  createdAt: v.number(),
})
  .index("by_device", ["deviceId"])
  .index("by_clerk", ["clerkId"]),

// Squads
squads: defineTable({
  code: v.string(),      // 6-char join code
  name: v.string(),
  createdBy: v.string(), // deviceId
  encryptionKey: v.string(),  // For mesh encryption
  festivalId: v.optional(v.string()),
  expiresAt: v.number(),  // Squad expires after festival
  createdAt: v.number(),
})
  .index("by_code", ["code"]),

// Squad Members
squadMembers: defineTable({
  squadId: v.id("squads"),
  deviceId: v.string(),
  displayName: v.string(),
  color: v.string(),
  joinedAt: v.number(),
  lastSeenAt: v.number(),
})
  .index("by_squad", ["squadId"])
  .index("by_device", ["deviceId"]),

// Locations (synced when online)
locations: defineTable({
  deviceId: v.string(),
  squadId: v.id("squads"),
  latitude: v.number(),
  longitude: v.number(),
  accuracy: v.number(),
  batteryLevel: v.number(),
  status: v.string(),
  source: v.string(),  // "gps" | "mesh" | "manual"
  timestamp: v.number(),
})
  .index("by_device", ["deviceId", "timestamp"])
  .index("by_squad", ["squadId", "timestamp"]),

// Beacons
beacons: defineTable({
  squadId: v.id("squads"),
  deviceId: v.string(),
  displayName: v.string(),
  latitude: v.number(),
  longitude: number(),
  label: v.optional(v.string()),
  createdAt: v.number(),
  expiresAt: v.number(),
})
  .index("by_squad", ["squadId"]),

// Festivals (for offline maps)
festivals: defineTable({
  name: v.string(),
  slug: v.string(),
  bounds: v.object({
    north: v.number(),
    south: v.number(),
    east: v.number(),
    west: v.number(),
  }),
  mapUrl: v.string(),  // Offline map tiles
  stages: v.array(v.object({
    name: v.string(),
    latitude: v.number(),
    longitude: v.number(),
  })),
  landmarks: v.array(v.object({
    name: v.string(),
    latitude: v.number(),
    longitude: v.number(),
    icon: v.string(),
  })),
})
  .index("by_slug", ["slug"]),
```

---

## App Structure (Expo Router)

```
app/
├── (tabs)/
│   ├── _layout.tsx
│   ├── index.tsx          # Compass view (main)
│   ├── squad.tsx          # Squad management
│   ├── map.tsx            # Festival map
│   └── settings.tsx       # Settings + profile
├── squad/
│   ├── create.tsx         # Create new squad
│   ├── join.tsx           # Join via QR/code
│   └── [id].tsx           # Squad detail
├── friend/
│   └── [id].tsx           # Navigate to specific friend
├── onboarding/
│   ├── index.tsx          # Quick intro
│   └── permissions.tsx    # BLE + location permissions
└── _layout.tsx
```

---

## Bluetooth Mesh Protocol

### Service Definition

```typescript
const FESTIVAL_COMPASS_SERVICE = "FC00";
const LOCATION_CHARACTERISTIC = "FC01";  // Write: broadcast location
const RELAY_CHARACTERISTIC = "FC02";     // Read: receive relayed packets

// Packet structure (optimized for BLE MTU)
interface MeshPacket {
  version: 1;                    // 1 byte
  type: PacketType;              // 1 byte
  senderId: string;              // 8 bytes (truncated device ID)
  squadId: string;               // 6 bytes (squad code)
  sequence: number;              // 2 bytes (dedup)
  hopCount: number;              // 1 byte
  ttl: number;                   // 1 byte
  payload: LocationPayload;      // Variable
  signature: string;             // 4 bytes (squad key verification)
}

interface LocationPayload {
  lat: number;       // 4 bytes (float)
  lng: number;       // 4 bytes (float)
  accuracy: number;  // 1 byte (meters, capped at 255)
  battery: number;   // 1 byte (percentage)
  status: number;    // 1 byte (enum)
  timestamp: number; // 4 bytes (relative seconds)
}
// Total: ~35 bytes per packet (fits in single BLE advertisement)
```

### Relay Logic

```typescript
class MeshRelay {
  private seenPackets = new LRUCache<string, number>(1000);
  private mySquads: Set<string>;

  shouldRelay(packet: MeshPacket): boolean {
    // Don't relay own packets
    if (packet.senderId === myDeviceId) return false;

    // Don't relay if seen recently
    const packetId = `${packet.senderId}-${packet.sequence}`;
    if (this.seenPackets.has(packetId)) return false;

    // Don't relay if TTL expired
    if (packet.ttl <= 0) return false;

    // Don't relay if max hops reached
    if (packet.hopCount >= 10) return false;

    // Mark as seen
    this.seenPackets.set(packetId, Date.now());

    return true;
  }

  relay(packet: MeshPacket) {
    const relayedPacket = {
      ...packet,
      hopCount: packet.hopCount + 1,
      ttl: packet.ttl - 1,
    };

    this.broadcast(relayedPacket);
  }
}
```

---

## Smartwatch Architecture

### Apple Watch (watchOS)

```swift
// WatchConnectivity for phone-watch sync
// Standalone mode when phone unavailable

struct CompassView: View {
    @StateObject var locationService = LocationService.shared
    @State var selectedFriend: Friend?

    var body: some View {
        ZStack {
            // Direction arrow (rotates to point at friend)
            DirectionArrow(bearing: bearing(to: selectedFriend))
                .rotationEffect(.degrees(arrowRotation))

            // Distance indicator
            VStack {
                Spacer()
                Text(distanceText)
                    .font(.title2)
                Text(selectedFriend?.name ?? "Select friend")
                    .font(.caption)
            }
        }
        .onReceive(locationService.$friendLocations) { locations in
            updateDirections(locations)
        }
    }
}

// Haptic feedback
func vibrateDirection(_ direction: Direction) {
    switch direction {
    case .ahead:
        WKInterfaceDevice.current().play(.click)
    case .left:
        WKInterfaceDevice.current().play(.directionUp)
        // Plus left-weighted custom haptic
    case .close:
        WKInterfaceDevice.current().play(.success)
    case .found:
        WKInterfaceDevice.current().play(.notification)
    }
}
```

### Wear OS (Kotlin)

```kotlin
@Composable
fun CompassScreen(viewModel: CompassViewModel) {
    val selectedFriend by viewModel.selectedFriend.collectAsState()
    val bearing by viewModel.bearing.collectAsState()
    val distance by viewModel.distance.collectAsState()

    Box(modifier = Modifier.fillMaxSize()) {
        // Rotating arrow
        DirectionArrow(
            bearing = bearing,
            modifier = Modifier.align(Alignment.Center)
        )

        // Distance at bottom
        Column(
            modifier = Modifier.align(Alignment.BottomCenter),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                text = formatDistance(distance),
                style = MaterialTheme.typography.display2
            )
            Text(
                text = selectedFriend?.name ?: "Select friend",
                style = MaterialTheme.typography.caption1
            )
        }
    }
}
```

---

## Phase 2 Features

### AR Friend Finder
- Point camera at crowd
- Friends appear as floating AR beacons
- Shows name, distance, direction

### Crowd Density Heatmap
- Aggregate mesh data
- Show real-time density on map
- Find clearest path to friend

### Schedule Sync
- Import festival schedule
- See which squad members going to which sets
- "Jake is headed to Disclosure - you marked this too!"

### Memory Pins
- Drop pins at special moments
- Add photos
- Post-festival: shareable map of memories

---

## Phase 3 Features

### Friend Chain
- Friend's phone died? Find someone who saw them
- Social graph becomes mesh fallback

### SOS Chain
- Emergency alert to squad
- If no response, expand to nearby users
- Optional connection to festival security

### Festival Partnerships
- Official festival integration
- Embedded offline maps
- Stage schedules
- Push notifications for headliners

---

## Battery Optimization

```typescript
// Adaptive broadcast frequency
function getBroadcastInterval(state: UserState): number {
  switch (state) {
    case 'moving':    return 5000;   // 5 seconds
    case 'stationary': return 30000; // 30 seconds
    case 'lowBattery': return 60000; // 1 minute
    case 'background': return 15000; // 15 seconds
  }
}

// Reduce GPS polling at night
// Use mesh-received locations when available
// Batch network syncs when connectivity found
```

---

## Onboarding Flow (30 seconds)

```
Screen 1: "Find Friends Without Service"
         [Get Started]

Screen 2: "Enable Bluetooth & Location"
         [Allow] → System permissions

Screen 3: "Create or Join Squad"
         [Create Squad] | [Join Squad]

If Create:
         "Share this code with your crew"
         [QR Code] [Code: ABC123]

If Join:
         [Scan QR] | [Enter Code: ______]

Screen 4: "You're Ready!"
         "Point your phone toward friends"
         [Enter Festival]
```

---

## Success Metrics

- **Core**: Find friend in <5 minutes via mesh only
- **Adoption**: 30%+ of squad members have app (mesh works)
- **Battery**: <15% drain over 8 hours active use
- **Viral**: "How did you find me?!" → app download conversion

---

## Differentiation from Competitors

| Feature | Totem | Crowd Compass | Festival Compass |
|---------|-------|---------------|------------------|
| Price | $69 | $200 | FREE |
| Friends | 4 max | Unlimited | Unlimited |
| Messaging | No | Yes | Yes (presets) |
| Smartwatch | No | No | YES |
| Hardware | Required | Required | Phone only |
| Range | 1km | 3mi | Unlimited (mesh) |

---

## Commands to Start

```bash
# Create Expo app
npx create-expo-app@latest festival-compass --template blank-typescript

# Install dependencies
cd festival-compass
npx expo install expo-location expo-router expo-notifications
npm install convex @clerk/clerk-expo nativewind zustand
npm install react-native-ble-plx  # Bluetooth mesh

# Setup Convex
npx convex dev
```

---

This prompt contains everything needed to build Festival Compass. The killer features are:
1. **Bluetooth mesh** - works without cell service
2. **Haptic compass** - smartwatch direction to friends
3. **30-second squad setup** - no accounts, just scan
