# Virtual Traveler — Proposal

*A premium subscription platform that lets people with reduced mobility experience live, first-person travel through a remote human guide.*

## 1. Vision

Travel should not be gated by a working body. Virtual Traveler pairs paying subscribers with on-the-ground human "travelers" wearing head-mounted cameras, streaming live point-of-view footage from real destinations. Subscribers don't just watch — depending on their tier, they can chat, direct, or book private one-on-one sessions, turning a passive video into a personal trip.

## 2. The Problem

Existing options for housebound or mobility-limited people are unsatisfying:

- **Pre-recorded travel video** (YouTube, Netflix docs) is polished but impersonal and non-interactive.
- **VR travel apps** require headsets that many target users cannot comfortably wear, and the content is sparse and synthetic.
- **Video calls with family abroad** are warm but ad-hoc and not designed for sustained, high-quality viewing.

None of these deliver the feeling of *being there with someone*, in real time, in a real place, with agency.

## 3. The Solution

A two-sided platform:

- **Travelers** (vetted students, influencers, semi-professional guides) carry a head-mounted camera and a phone-tethered streaming rig to destinations. They are paid per session.
- **Subscribers** access the live stream and a growing on-demand library of past sessions through apps on phone, tablet, web, and TV. They interact through chat and — at higher tiers — direct requests or private bookings.

Every live session is recorded and curated into the on-demand library, so the platform always has fresh content even when no one is broadcasting live.

## 4. Target Customer

A mixed audience of **mobility-reduced adults with disposable income**:

- Wheelchair users, post-stroke patients, people with chronic illness limiting travel.
- Elderly subscribers in care or at home, sometimes assisted by a caregiver.
- A smaller cohort with severe motor disabilities who may use adaptive input.

Subscription pricing is deliberately premium — this is closer to a concierge service than a streaming app. Production quality, reliability, and emotional warmth matter more than scale.

## 5. How It Works

**Customer journey**

1. Sign up, pick a tier, browse the upcoming live schedule and on-demand library.
2. Join a live session — watch in full screen with captions and ambient audio.
3. Chat with the traveler and other viewers; at higher tiers, send requests ("can you walk to the fountain?") or book a private session.
4. Re-watch favorite recordings on demand.

**Traveler journey**

1. Apply, get vetted (background check, on-camera interview, trial run).
2. Receive a hardware kit and onboarding (etiquette, safety, accessibility-aware narration).
3. Schedule sessions through the traveler app, broadcast live, get paid per session + tips.

## 6. Subscription Tiers

| Tier | Price (TBD) | Features |
|---|---|---|
| **Basic** | low | Watch live + on-demand library, public chat |
| **Plus** | mid | Request privileges during live sessions, priority queue, HD streams |
| **Premium** | high | Private 1:1 sessions, bookable on demand, scheduled recurring trips |

Tier design intentionally maps customer privilege to traveler workload, so payouts can scale with the price point.

## 7. MVP Scope

**One-city pilot, tech-serious.**

- A single launch city (TBD — candidates: Rome, Kyoto, Barcelona).
- 2–3 vetted travelers running a regular schedule.
- 5–20 paying beta subscribers across the three tiers.
- Mobile (iOS + Android), tablet, and web client. TV client deferred.
- Manually curated session schedule; no marketplace search yet.

**Goal of the MVP:** prove that subscribers will pay premium prices, that the format is emotionally engaging, and that the live-plus-library loop produces enough content to justify the subscription between live sessions.

## 8. Tech Architecture (High Level)

```
[Head-cam + phone rig] ──► [WebRTC ingest / SFU] ──► [Live distribution]
                                   │                        │
                                   ▼                        ▼
                          [Recording pipeline]      [Mobile / Web / Tablet apps]
                                   │                        │
                                   ▼                        ▼
                            [Object storage] ◄──── [On-demand playback]

                          [Backend services]
                          • Accounts, auth, tiers
                          • Scheduling & bookings
                          • Chat & request channel
                          • Payments / payouts
                          • Moderation & safety
```

**Key choices to make explicit early:**

- **Streaming:** WebRTC-based stack (e.g., LiveKit / mediasoup / Cloudflare Realtime) for sub-second latency on live, HLS for on-demand playback.
- **Hardware:** off-the-shelf head-mounted action cam with stabilization + a tethered phone for connectivity; not custom hardware in v1.
- **Backend:** standard cloud stack; payments via Stripe; identity with social + email login.
- **Apps:** cross-platform client (likely React Native or Flutter) sharing core logic with a web app.
- **Accessibility:** large-text mode, high-contrast theme, captions, screen-reader-friendly nav, voice-input for chat — designed in from day one, not retrofitted.

## 9. Key Risks & Open Questions

- **Traveler safety & liability** — what insurance, location-sharing, and panic-button features are needed?
- **Bystander privacy & local recording laws** — varies by country; need consent posture and a takedown workflow.
- **Motion sickness** — head-cam POV can be nauseating; stabilization, narration cadence, and pacing matter.
- **Content moderation** — both ways: viewer requests must not put travelers at risk; chat must be safe for vulnerable users.
- **Unit economics** — can premium pricing cover paid travelers + bandwidth + ops? Pilot must answer this.
- **Trust & vetting** — partnering with care homes, disability charities, or rehab clinics could accelerate credibility and distribution.

## 10. Next Steps

1. Validate willingness-to-pay with 10–20 interviews in the target audience.
2. Pick the launch city and recruit the first 2–3 travelers.
3. Spike the streaming stack end-to-end (head-cam → viewer on a phone) before building the product surface.
4. Draft the implementation plan from this proposal.
