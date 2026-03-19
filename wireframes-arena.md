# FSP Arena -- Wireframes & User Flows

## Design Principles

1. **One thing per screen** -- each view has a single purpose
2. **Progressive disclosure** -- show only what's needed now
3. **Reduce to essentials** -- if it can be removed, remove it
4. **Clear next action** -- every screen has one obvious CTA
5. **Familiar patterns** -- tabs, cards, steppers -- no novelty for novelty's sake

---

## Information Architecture

```
/arenas                     Explore (browse + search)
/arenas/:id                 Arena Detail
/arenas/:id/join            Join Flow (3 steps)
/create                     Create Arena (6-step wizard)
/dashboard                  Captain Dashboard (tabs)
```

---

## Flow 1: EXPLORE ARENAS (Player)

Purpose: Find an arena and decide to join.

### Screen 1.1 -- Explore

```
+--------------------------------------------------+
|  [FSP.]                              [@] [=]     |
+--------------------------------------------------+
|                                                    |
|  EXPLORE ARENAS                                    |
|                                                    |
|  +----------------------------------------------+ |
|  | Q  Search arenas, hosts, sports...           | |
|  +----------------------------------------------+ |
|                                                    |
|  [All] [Trending] [Beer Pong] [Squash] [Bowling]  |
|                                                    |
|  +----------------------------------------------+ |
|  |  +------------------+  +------------------+  | |
|  |  | //////////////// |  | //////////////// |  | |
|  |  | // cover img  // |  | // cover img  // |  | |
|  |  | //////////////// |  | //////////////// |  | |
|  |  |                  |  |                  |  | |
|  |  | NELK Boys        |  | World Premier    |  | |
|  |  | Beer Pong        |  | Squash           |  | |
|  |  |                  |  |                  |  | |
|  |  | 2.4K joined      |  | 1.8K joined      |  | |
|  |  | 45 days left     |  | 60 days left     |  | |
|  |  |                  |  |                  |  | |
|  |  | $399 entry       |  | $399 entry       |  | |
|  |  |                  |  |                  |  | |
|  |  | [    VIEW    ]   |  | [    VIEW    ]   |  | |
|  |  +------------------+  +------------------+  | |
|  |                                                | |
|  |  +------------------+                          | |
|  |  | //////////////// |                          | |
|  |  | // cover img  // |                          | |
|  |  | //////////////// |                          | |
|  |  |                  |                          | |
|  |  | World Bowling    |                          | |
|  |  | League           |                          | |
|  |  | Bowling          |                          | |
|  |  |                  |                          | |
|  |  | 1.2K joined      |                          | |
|  |  | 30 days left     |                          | |
|  |  |                  |                          | |
|  |  | $399 entry       |                          | |
|  |  |                  |                          | |
|  |  | [    VIEW    ]   |                          | |
|  |  +------------------+                          | |
|  +----------------------------------------------+ |
+--------------------------------------------------+
```

**Interaction notes:**
- Filter chips horizontally scroll on mobile
- Cards are 2-col grid on desktop, 1-col on mobile
- Trending = sorted by new joins this week
- Search is instant-filter (client-side for 3 arenas, API for scale)


### Screen 1.2 -- Arena Detail

```
+--------------------------------------------------+
|  [<- Back]                           [Share]      |
+--------------------------------------------------+
|                                                    |
|  +----------------------------------------------+ |
|  | //////////////////////////////////////////// | |
|  | ///////////  COVER IMAGE  ////////////////// | |
|  | //////////////////////////////////////////// | |
|  +----------------------------------------------+ |
|                                                    |
|  (o) NELK Boys                                     |
|  HOST                                              |
|                                                    |
|  NELK Boys Arena                                   |
|  The ultimate beer pong experience. Compete        |
|  against the best for massive prizes.              |
|                                                    |
|  +-------------+  +-------------+  +------------+ |
|  | 2,400       |  | 1           |  | 45         | |
|  | Participants|  | Sport       |  | Days Left  | |
|  +-------------+  +-------------+  +------------+ |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  REWARD                                            |
|                                                    |
|  +----------------------------------------------+ |
|  | //////////////// |  Trip to Cancun +          | |
|  | // reward img // |  $10,000 Cash Prize        | |
|  | //////////////// |                            | |
|  |                  |  Top 15 performers win.     | |
|  |                  |  5 Golden Ticket wild cards. | |
|  +----------------------------------------------+ |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  DIVISIONS                                         |
|                                                    |
|  Premier  [====75 seats====]  Gold|Silver|Bronze   |
|  Challenger  [open]           Gold|Silver|Bronze   |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  ENTRY                                             |
|                                                    |
|  $399  or  5,000 SP                                |
|                                                    |
|  [          JOIN THIS ARENA          ]             |
|                                                    |
+--------------------------------------------------+
```

**Interaction notes:**
- Single scrollable page, no tabs
- Stats row uses 3 compact KPI cards
- Reward section shows hero image + description side by side
- Division visual is a simple capacity bar
- Sticky CTA at bottom on mobile


### Screen 1.3 -- Join Flow (3 steps)

Simplified from PRD's 5 steps to 3 essential steps.

```
Step 1 of 3: SELECT SPORT
+--------------------------------------------------+
|  [<- Back]          Join NELK Boys                |
+--------------------------------------------------+
|                                                    |
|  [ 1 ]---[ 2 ]---[ 3 ]                            |
|  Sport   Review   Pay                              |
|                                                    |
|  SELECT YOUR SPORT                                 |
|                                                    |
|  +----------------------------------------------+ |
|  |  (o) Beer Pong                        $399   | |
|  +----------------------------------------------+ |
|                                                    |
|  Already in this arena?                            |
|  2nd sport: $199.50 (50% subsidy)                  |
|                                                    |
|  [           CONTINUE           ]                  |
|                                                    |
+--------------------------------------------------+


Step 2 of 3: REVIEW
+--------------------------------------------------+
|  [<- Back]          Join NELK Boys                |
+--------------------------------------------------+
|                                                    |
|  [ 1 ]---[*2*]---[ 3 ]                            |
|  Sport   Review   Pay                              |
|                                                    |
|  REVIEW YOUR ENTRY                                 |
|                                                    |
|  Arena:    NELK Boys                               |
|  Sport:    Beer Pong                               |
|  Entry:    $399                                    |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  REWARD PREVIEW                                    |
|  Trip to Cancun + $10,000 Cash                     |
|  Top 15 win  |  5 Golden Ticket slots              |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  CAPTAIN PATH                                      |
|  Build a squad of 30 paid members to become        |
|  a Captain and earn monthly payouts.               |
|                                                    |
|  [           CONTINUE TO PAY           ]           |
|                                                    |
+--------------------------------------------------+


Step 3 of 3: PAYMENT
+--------------------------------------------------+
|  [<- Back]          Join NELK Boys                |
+--------------------------------------------------+
|                                                    |
|  [ 1 ]---[ 2 ]---[*3*]                            |
|  Sport   Review   Pay                              |
|                                                    |
|  CHOOSE PAYMENT                                    |
|                                                    |
|  +----------------------------------------------+ |
|  |  [Apple Pay logo]    Pay with Apple Pay       | |
|  +----------------------------------------------+ |
|                                                    |
|  +----------------------------------------------+ |
|  |  [Card icon]         Credit / Debit Card      | |
|  +----------------------------------------------+ |
|                                                    |
|  +----------------------------------------------+ |
|  |  [Affirm logo]       Pay over time            | |
|  +----------------------------------------------+ |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  +----------------------------------------------+ |
|  |  [SP icon]  Burn 5,000 SP instead             | |
|  |             You have 12,400 SP                | |
|  +----------------------------------------------+ |
|                                                    |
|  ------------------------------------------------  |
|  Total: $399                                       |
|                                                    |
|  [          CONFIRM & JOIN          ]              |
|                                                    |
+--------------------------------------------------+
```

**Interaction notes:**
- 3-step stepper replaces PRD's 5 steps (sport select, review+reward, pay)
- SP burn option is secondary, below the fold
- After payment: success screen with confetti, "Invite friends to your squad" CTA

---

## Flow 2: CREATE ARENA (Creator/Host)

Purpose: Set up a new arena in 6 focused steps.

### Screen 2.0 -- Wizard Shell

Every step shares this shell:

```
+--------------------------------------------------+
|  [X Close]                    Step N of 6         |
+--------------------------------------------------+
|  [===========progress bar============>........]   |
|                                                    |
|  STEP TITLE                                        |
|  Short description of what to do.                  |
|                                                    |
|  +----------------------------------------------+ |
|  |                                                | |
|  |          (step-specific content)               | |
|  |                                                | |
|  +----------------------------------------------+ |
|                                                    |
|  [  <- BACK  ]                  [  CONTINUE ->  ] |
|                                                    |
+--------------------------------------------------+
```

### Step 1: BASICS

```
|  CREATE YOUR ARENA                                 |
|  Name it, describe it, brand it.                   |
|                                                    |
|  Arena Name                                        |
|  +----------------------------------------------+ |
|  |                                          0/50 | |
|  +----------------------------------------------+ |
|                                                    |
|  Description                                       |
|  +----------------------------------------------+ |
|  |                                               | |
|  |                                        0/500  | |
|  +----------------------------------------------+ |
|                                                    |
|  Cover Image (16:9)                                |
|  +----------------------------------------------+ |
|  |                                                | |
|  |     [cloud icon]                               | |
|  |     Drag & drop or click to upload             | |
|  |     Recommended: 1920 x 1080                   | |
|  |                                                | |
|  +----------------------------------------------+ |
|                                                    |
|  Logo (Square)                                     |
|  +--------+                                        |
|  | [+]    |  Upload square logo                    |
|  +--------+                                        |
|                                                    |
|  Season Dates                                      |
|  +------------------+  +------------------+        |
|  | Start: MM/DD/YY  |  | End: MM/DD/YY    |        |
|  +------------------+  +------------------+        |
```

### Step 2: SPORTS

```
|  ADD SPORTS                                        |
|  Choose which sports compete in your arena.        |
|                                                    |
|  +----------------------------------------------+ |
|  | Select sport              [v]                 | |
|  +----------------------------------------------+ |
|                                                    |
|  Added:                                            |
|  +----------------------------------------------+ |
|  |  Beer Pong                  $399     [trash]  | |
|  +----------------------------------------------+ |
|                                                    |
|  [+ Add another sport]                             |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  MULTI-SPORT SUBSIDY                               |
|  Discount for players joining 2+ sports:           |
|                                                    |
|  [====O================] 50%                       |
|  2nd sport entry: $199.50                          |
```

### Step 3: REWARD

```
|  SET THE REWARD                                    |
|  What are players competing for?                   |
|                                                    |
|  Reward Title                                      |
|  +----------------------------------------------+ |
|  |                                          0/60 | |
|  +----------------------------------------------+ |
|                                                    |
|  Description                                       |
|  +----------------------------------------------+ |
|  |                                               | |
|  |                                       0/1000  | |
|  +----------------------------------------------+ |
|                                                    |
|  Hero Image (min 1200x800)                         |
|  +----------------------------------------------+ |
|  |     [cloud icon]                               | |
|  |     Drag & drop or click to upload             | |
|  +----------------------------------------------+ |
|                                                    |
|  Gallery (up to 5)                                 |
|  +------+  +------+  +------+  +------+  +------+ |
|  | [+]  |  | [+]  |  | [+]  |  | [+]  |  | [+]  | |
|  +------+  +------+  +------+  +------+  +------+ |
|                                                    |
|  WINNING SLOTS                                     |
|  Performance-based:  [  15  ]                      |
|  Golden Ticket:      [   5  ]                      |
```

### Step 4: DIVISIONS

```
|  CONFIGURE DIVISIONS                               |
|  Set capacity and tier allocation.                  |
|                                                    |
|  PREMIER DIVISION                                  |
|  Seat Cap:  [  75  ]                               |
|                                                    |
|  CHALLENGER DIVISION                               |
|  Capacity:  Open (unlimited)                       |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  TIER ALLOCATION           Must total 100%         |
|                                                    |
|  Gold     [========O=============] 50%             |
|  Silver   [=====O================] 30%             |
|  Bronze   [===O==================] 20%             |
|                                       Total: 100%  |
|                                                    |
|  PREVIEW                                           |
|  +----------------------------------------------+ |
|  |  Premier Gold:   ~38 seats  |  50% of pool   | |
|  |  Premier Silver: ~23 seats  |  30% of pool   | |
|  |  Premier Bronze: ~14 seats  |  20% of pool   | |
|  +----------------------------------------------+ |
```

### Step 5: REVENUE

```
|  REVENUE SPLITS                                    |
|  Decide how entry fees are distributed.            |
|                                                    |
|  Host         [============O=========] 60%         |
|  Captain Pool [====O=================] 15%         |
|  Platform     [======O===============] 25%         |
|                                       Total: 100%  |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  LIVE CALCULATOR                                   |
|                                                    |
|  If [10,000] players join at $399:                 |
|                                                    |
|  +----------------------------------------------+ |
|  |  Total Revenue:    $3,990,000                 | |
|  |                                                | |
|  |  Host:             $2,394,000    (60%)        | |
|  |  Captain Pool:       $598,500    (15%)        | |
|  |  Platform:           $997,500    (25%)        | |
|  +----------------------------------------------+ |
```

### Step 6: REVIEW & LAUNCH

```
|  REVIEW & LAUNCH                                   |
|  Everything looks good? Launch it.                  |
|                                                    |
|  +----------------------------------------------+ |
|  | ////////////////  NELK Boys Arena             | |
|  | // cover img //   Beer Pong                   | |
|  | ////////////////  Jun 1 - Aug 30, 2026        | |
|  +----------------------------------------------+ |
|                                                    |
|  SPORTS          $399 / sport (50% subsidy)        |
|  REWARD          Trip to Cancun + $10K             |
|                  15 winners + 5 Golden Tickets      |
|  DIVISIONS       Premier: 75 | Challenger: Open    |
|  TIERS           50% / 30% / 20%                   |
|  SPLITS          Host 60% | Captains 15% | FSP 25% |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  After launch, your arena enters a 24-hour         |
|  platform review before going live.                |
|                                                    |
|  [          LAUNCH ARENA          ]                |
|                                                    |
+--------------------------------------------------+
```

---

## Flow 3: CAPTAIN DASHBOARD

Purpose: Captains track their rank, squad, and earnings.

### Screen 3.1 -- Dashboard (Tabbed)

```
+--------------------------------------------------+
|  [FSP.]                              [@] [=]     |
+--------------------------------------------------+
|                                                    |
|  NELK Boys Arena                                   |
|  Beer Pong  |  Season 1  |  45 days left           |
|                                                    |
|  +----------------------------------------------+ |
|  | YOUR STATUS                                    | |
|  |                                                | |
|  | Tier: PREMIER GOLD     Rank: #3                | |
|  | NCS:  4,820            Squad: 48 members       | |
|  | This month: $4,280                              | |
|  +----------------------------------------------+ |
|                                                    |
|  [Leaderboard]  [My Squad]  [Payouts]              |
|                                                    |
```

### Tab: LEADERBOARD

```
|  [Leaderboard*]  [My Squad]  [Payouts]             |
|                                                    |
|  +----------------------------------------------+ |
|  | Division: [Premier v]    Tier: [All v]        | |
|  +----------------------------------------------+ |
|                                                    |
|  #   Captain          Squad       NCS    Tier      |
|  ------------------------------------------------  |
|  1   @beer_king       King Pong   6,120  P:GOLD   |
|  2   @pong_master     Pong Stars  5,440  P:GOLD   |
|  3   @mookie_butts    Team Mook   4,820  P:GOLD   |  <- you
|  4   @cup_hero        Cup Squad   4,210  P:GOLD   |
|  5   @tosser          The Toss    3,890  P:GOLD   |
|  ·                                                  |
|  ·                                                  |
|  11  @rookie_1        New Kids    2,100  P:SILVER  |
|  ------------------------------------------------  |
|                                                    |
|  Tap any captain to see NCS breakdown              |
```

### Tab: MY SQUAD

```
|  [Leaderboard]  [My Squad*]  [Payouts]             |
|                                                    |
|  Team Mook  |  48 members  |  94% active           |
|                                                    |
|  REFERRAL LINK                                     |
|  +----------------------------------------------+ |
|  | fsp.app/join/nelk/mookie_butts        [Copy]  | |
|  +----------------------------------------------+ |
|                                                    |
|  REFERRAL TREE                                     |
|  +----------------------------------------------+ |
|  |  Depth 1:  12 paid  |  avg 8.2 sessions       | |
|  |  Depth 2:  24 paid  |  avg 6.1 sessions       | |
|  |  Depth 3:  12 paid  |  avg 4.8 sessions       | |
|  +----------------------------------------------+ |
|                                                    |
|  MEMBERS                      Sort: [Recent v]     |
|  ------------------------------------------------  |
|  @player_1     D1   8 sessions   Active            |
|  @player_2     D1   12 sessions  Active            |
|  @player_3     D2   5 sessions   Active            |
|  @player_4     D2   3 sessions   Inactive          |
|  ...                                                |
```

### Tab: PAYOUTS

```
|  [Leaderboard]  [My Squad]  [Payouts*]             |
|                                                    |
|  TOTAL EARNED                                      |
|  +----------------------------------------------+ |
|  |                 $12,840                        | |
|  |            3 months active                     | |
|  +----------------------------------------------+ |
|                                                    |
|  PAYOUT HISTORY                                    |
|  ------------------------------------------------  |
|  Mar 2026    $4,280    P:GOLD    Paid              |
|  Feb 2026    $4,120    P:GOLD    Paid              |
|  Jan 2026    $4,440    P:GOLD    Paid              |
|  ------------------------------------------------  |
|                                                    |
|  TIER BREAKDOWN (This Month)                       |
|  +----------------------------------------------+ |
|  | Premier Gold:    $42,800 pool (10 captains)   | |
|  |   Your share:     $4,280 (NCS: 4,820)        | |
|  +----------------------------------------------+ |
|                                                    |
|  PROMOTION / RELEGATION LOG                        |
|  ------------------------------------------------  |
|  Mar: P:GOLD -> P:GOLD  [=]  Held position        |
|  Feb: P:SILVER -> P:GOLD [^] Promoted              |
|  Jan: -- -> P:SILVER [NEW]   First placement       |
```

---

## Flow 4: POST-JOIN SUCCESS

```
+--------------------------------------------------+
|                                                    |
|                                                    |
|                    [checkmark]                      |
|                                                    |
|              YOU'RE IN                              |
|                                                    |
|         NELK Boys Arena                            |
|         Beer Pong                                  |
|                                                    |
|  ------------------------------------------------  |
|                                                    |
|  BUILD YOUR SQUAD                                  |
|  Recruit 30 paid members to become a Captain       |
|  and start earning monthly payouts.                |
|                                                    |
|  Your referral link:                               |
|  +----------------------------------------------+ |
|  | fsp.app/join/nelk/your_handle         [Copy]  | |
|  +----------------------------------------------+ |
|                                                    |
|  [       SHARE WITH FRIENDS       ]                |
|                                                    |
|  [       GO TO ARENA HOME         ]                |
|                                                    |
+--------------------------------------------------+
```

---

## Flow 5: OPS REVIEW (Admin)

Minimal admin view for approving arena launches.

```
+--------------------------------------------------+
|  [FSP.]  OPERATIONS                    [@admin]   |
+--------------------------------------------------+
|                                                    |
|  PENDING REVIEWS                                   |
|                                                    |
|  +----------------------------------------------+ |
|  | NELK Boys Arena                               | |
|  | Submitted: Mar 19, 2026                       | |
|  | Host: @nelkboys                               | |
|  | Sport: Beer Pong | Entry: $399                | |
|  | Splits: 60/15/25                              | |
|  |                                                | |
|  | [  REVIEW DETAILS  ]                          | |
|  | [  APPROVE  ]  [  REJECT  ]                   | |
|  +----------------------------------------------+ |
|                                                    |
```

---

## Screen Inventory (Total: 11 unique views)

| # | Screen | Route | Flow |
|---|--------|-------|------|
| 1 | Explore Arenas | `/arenas` | Player |
| 2 | Arena Detail | `/arenas/:id` | Player |
| 3 | Join Step 1: Sport | `/arenas/:id/join` | Player |
| 4 | Join Step 2: Review | `/arenas/:id/join` | Player |
| 5 | Join Step 3: Pay | `/arenas/:id/join` | Player |
| 6 | Join Success | `/arenas/:id/joined` | Player |
| 7 | Create Arena (6-step wizard) | `/create` | Creator |
| 8 | Captain Dashboard | `/dashboard` | Captain |
| 9 | Ops Review | `/ops/reviews` | Admin |
| 10 | Arena Selector | `/dashboard` (dropdown) | Captain |
| 11 | NCS Detail Modal | overlay on leaderboard | Captain |

---

## Responsive Strategy

- **Desktop (960px+):** 2-col card grids, side-by-side layouts, full nav
- **Tablet (max 968px):** 2-col grids maintained, tighter spacing
- **Mobile (max 640px):** 1-col stacked, sticky bottom CTAs, horizontal scroll for filters
- All using FSP Web DNA (Archivo font, #0000FF blue, 20px radius cards)

---

## Awaiting Approval

Please review these wireframes. Once approved, I will build:
1. Vite + React project scaffold
2. Global styles (FSP Web DNA tokens)
3. Shared components (Nav, Cards, Buttons, Stepper, Tabs)
4. All 11 screens with routing
5. Responsive CSS for all breakpoints
