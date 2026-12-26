# AdGuard Mobile — Project State
_Last updated: August 2026_

---

## Project Overview

React Native + Expo companion app for AdGuard Home.
- **Repo**: https://github.com/samagit/adguard-mobile
- **Package**: `com.samagit.adguardmobile`
- **License**: GPL v3
- **Developer**: Magisoft Consulting Inc. (magisoft.ca)
- **GitHub username**: samagit

---

## Current Branches

| Branch | Purpose |
|--------|---------|
| `main` | Stable OSS version — includes demo mode, onboarding, OPNsense integration |
| `demo-mode` | Merged into `main` (Sep 2026) |

---

## Play Store Status

- **Account**: Magisoft org account (Google Play Console)
- **Status**: ✅ Published (Submission 4, full rollout)
- **Version**: 1.0.0 / versionCode 10
- **Published**: Sep 03, 2026
- **Listing**: https://play.google.com/store/apps/details?id=com.samagit.adguardmobile


**Demo credentials (in sign-in details):**
```
Host:     demo.adguard-mobile.app:3000
Username: google-play-tester
Password: SafePassword123!
```

---

## Project Structure

```
adguard-mobile/
├── App.tsx                          # Root — onboarding + nav + QueryClient
├── app.json                         # versionCode: 10, expo-build-properties
├── app/screens/
│   ├── dashboard.tsx
│   ├── devices.tsx                  # Online/offline sections
│   ├── login.tsx                    # Demo mode detection
│   ├── onboarding.tsx               # NEW — 3 slides, first launch only
│   └── querylog.tsx
├── components/
│   ├── DeviceDetailSheet.tsx        # Rename, type icon, block, delete
│   └── DeviceRow.tsx                # Offline prop, disabled toggle
├── hooks/
│   ├── useClientName.ts             # Sync names to AdGuard clients API
│   └── useDeviceType.ts             # SecureStore icon persistence
├── services/
│   ├── adguard.ts                   # AdGuard API + demo intercepts
│   ├── clientsApi.ts                # rename/delete persistent clients
│   ├── demoData.ts                  # NEW — fictional mock data
│   ├── deviceDetection.ts           # OSS-ready, macvendors.com API
│   └── opnsense.ts                  # DHCP lease fetch (dnsmasq)
├── stores/
│   └── auth.ts                      # AdGuard + OPNsense credentials
└── docs/
    ├── PRIVACY.html                 # GitHub Pages privacy policy
    └── screenshots/                 # 4 Play Store screenshots
```

---

## Key Features Implemented

### Core
- ✅ Login with SecureStore credential persistence
- ✅ Dashboard — DNS stats + protection toggle
- ✅ Query log — color-coded OK/BLOCKED
- ✅ Device discovery — paginated query log (up to 10k entries)
- ✅ Block/unblock toggle with optimistic UI update
- ✅ Device detail sheet — rename, type icon, delete record

### Device Management
- ✅ Online/offline sections (2hr threshold, collapsed offline by default)
- ✅ Offline toggle disabled (read-only)
- ✅ Discovery cooldown (5 minutes)
- ✅ 127.0.0.1 filtered from device list
- ✅ Double suffix naming bug fixed
- ✅ DHCP hostnames used as primary device names

### OPNsense Integration
- ✅ Optional — app works without it
- ✅ Endpoint: `GET /api/dnsmasq/leases/search?current=1&rowCount=1000`
- ✅ Uses `react-native-ssl-pinning` with `disableAllSecurity: true`
- ✅ Fields used: `hwaddr` (MAC), `address` (IP), `hostname`, `mac_info` (vendor)
- ✅ MAC stored alongside IP in AdGuard `ids[]` for stable device tracking
- ✅ Switched back to HTTPS

### Demo Mode
- ✅ Triggered by exact credential match only
- ✅ All API calls intercepted — no network calls made
- ✅ Fictional device names, IPs in `10.0.0.x` range
- ✅ Block/unblock works in memory during demo session

### Onboarding
- ✅ 3 slides shown on first launch only
- ✅ Stored in SecureStore key: `onboarding_complete`
- ✅ Skip button available

---

## Infrastructure

| Device | IP | MAC | Notes |
|--------|-----|-----|-------|
| OPNsense router | 192.168.1.1 | — | Dnsmasq DHCP for main LAN |
| TP-Link Archer AX90 | 192.168.1.145 | 90:9a:4a:1d:47:6f | WiFi AP |
| HomeBeast (desktop) | 192.168.3.126 | 88:ae:dd:70:ea:c9 | LAN2 |
| AI-RAG VM | 192.168.50.40 | — | Proxmox VM |
| Services VM | 192.168.50.30 | — | Proxmox VM |
| Son's phone | 192.168.1.127 | d2:b7:9c:31:0f:4a | Per-network stable randomized MAC |

- **OPNsense version**: 26.1.5
- **DHCP**: Dnsmasq (not Kea) serves main LAN
- **Kea DHCP**: serves IOT, LAN2, MGT, SRV interfaces only
- **Static leases**: set for main devices

---

## EAS Build Profiles

```json
preview:    APK (sideload testing)
production: AAB (Play Store)
```

Build from `demo-mode` branch for Play Store submissions.

---

- [x] ~~Switch OPNsense back to HTTPS~~ ✅ Done
- [x] ~~Merge `demo-mode` → `main` after Play Store approval~~ ✅ Done
- [x] ~~Tag v1.0.0 after Play Store approval~~ ✅ Done
- [x] ~~Update GitHub release with v0.2.0 APK~~ ✅ Published as v1.0.0
- [ ] SSL improvement: detect IP vs domain, toggle `rejectUnauthorized` accordingly
- [ ] Online detection: query log only has IPs not MACs — MAC-based online detection not yet possible
- [ ] `app.json` splash config needs migration to `expo-splash-screen` plugin (not blocking)

---

## Technical Notes

### react-native-ssl-pinning
Used for OPNsense HTTPS with self-signed cert:
```typescript
import { fetch as sslFetch } from 'react-native-ssl-pinning';
// disableAllSecurity: true — acceptable for local network
```
⚠️ Does NOT work in Expo Go — requires EAS build to test.

### usesCleartextTraffic
Set via `expo-build-properties` plugin in `app.json` (not directly in android block):
```json
["expo-build-properties", { "android": { "usesCleartextTraffic": true } }]
```

### MAC Randomization
Android 10+ uses per-network stable randomized MACs.
Son's phone `d2:b7:9c:31:0f:4a` is stable for your WiFi — safe to use for blocking.

### OPNsense API Auth
Uses Basic auth with API key as username and secret as password.
Generated in: OPNsense → System → Access → Users → API keys

### AdGuard clients ids[]
Both IP and MAC stored:
```
ids: ["192.168.1.105", "b0:41:1d:fc:ff:24"]
```
Allows stable device tracking even when IP changes via DHCP.

---

## Roadmap

### adguard-mobile (OSS)
- [ ] Per-device query log view
- [ ] Multiple AdGuard Home instance support
- [ ] iOS native build (needs Apple Developer account $99/yr)
- [ ] Dark/light theme toggle
- [ ] Domain-based SSL for OPNsense (detect IP vs domain)
- [ ] Play Store release

### SenseGuard (Commercial — private repo)
Three-layer network control via OPNsense:
1. **DHCP** — assign IPs by MAC, static leases
2. **Firewall** — block/allow internet by MAC (not bypassable with static IP)
3. **AdGuard Home** — DNS filtering on top

Key features planned:
- MAC-based blocking (no static IP bypass)
- Guest WiFi toggle (one tap on/off)
- Time-based schedules (auto block at bedtime)
- Guest access with expiry timer

---

## App Store Assets

| Asset | Status | Location |
|-------|--------|----------|
| App icon (512×512) | ✅ | `assets/icon.png` |
| Feature graphic (1024×500) | ✅ | `docs/adguard_mobile_feature_graphic.png` |
| Magisoft header (4096×2304) | ✅ | Play Console developer page |
| Magisoft icon (512×512) | ✅ | Play Console developer icon |
| Screenshots (4) | ✅ | `docs/screenshots/` |
| Privacy policy | ✅ | `https://samagit.github.io/adguard-mobile/docs/PRIVACY.html` |

---

## Play Store Listing

**Short description (73 chars):**
> Manage your AdGuard Home DNS filter from your phone. Free & open source.

**Package**: `com.samagit.adguardmobile`
**Category**: Tools
**Tags**: network, dns, privacy, self-hosted, home network
**Rating**: Everyone (E)
**Target age**: 18+
**Ads**: No
