# Health Factors

Health factors is what changes a kerbal's health. They can be of two types: ordinary and marginal.

## Ordinary Health Factors

* Assigned (kerbal is on a mission): -1 HP/day
* Living Space (scaled in proportion to crew/capacity ratio): -7 HP/day for a full vessel
* Not Alone (more than 1 kerbal on the vessel): +1 HP/day
* KSC (kerbal is recuperating in KSC, i.e. available): +5 HP/day

## Marginal Health Factors

Certain parts (Hitchhiker, crew cabins, and the Cupola) provide "marginal health change" bonuses. If a kerbal receives, say, a 3% marginal health change bonus, he/she will recover 3% of their lacking health (i.e. of the difference between their current HP and the maximum HP) every day. This change works in parallel with the normal health factors above.

_Example: A 5-star kerbal (maximum HP = 150) currently has 50 Health Points and is in a vessel that gives him a 5% marginal change bonus. The vessel is full and he has a crewmate. It means that he recovers (150 - 50) x 5% = 5 HP per day and loses (1 + 7 - 1) = 5 HP per day. It means that the marginal change balances out the "normal" change and his health will stay around 50 HP (33%) until the situation changes._

As you see, this mechanics may allow some kerbals to stay relatively healthy for an unlimited time. It may look cheaty, but the point is that: (1) there should be a way to design long-term missions without spamming crew space, (2) it requires a lot of heavy parts and therefore still difficult, (3) the balanced health level is usually far from 100% and may fall lower if circumstances change (e.g., new crew arrives and fills the station), (4) these bonuses require a lot of EC.

## Parts with Health Factors

* Hitchhiker: +3%, 1 EC/kerbal (part crew only)
* Mk1 Crew Cabin: +1%, 0.6 EC/kerbal (part crew only)
* Mk2 Crew Cabin: +2%, 1 EC/kerbal (part crew only)
* Mk3 Passenger Module: +2%, 0.75 EC/kerbal (part crew only)
* PPD-12 Cupola Module: +1%, 3 EC total (affects entire vessel)