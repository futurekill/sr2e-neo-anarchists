# Changelog

## 0.5.1 — 2026-12-19

- Verified on Foundry v14 (14.369): every compendium entry loads there. Foundry v13 still works. No content
  changes.

## 0.5.0 — 2026-12-12

Requires sr2e 0.183.0 (gear priced by a rating table).

### Added
- **Forged Credstick and ID (Fake SIN)** (p.103–104), Ratings 1–16, priced by the Creating a Credstick Table:
  Rating × 2,000¥ (1–4), × 10,000¥ (5–8), × 50,000¥ (9–12), × 250,000¥ (13+). Dropping it on a character asks for the
  Rating. It replaces the system's Fake SIN, whose price no book prints.

## 0.4.0 — 2026-11-15

Requires sr2e 0.156.0 (citations).

### Added
- **Citations**: every catalog item (and vehicle) records the page it's printed on (`system.citation`), shown as a badge on its sheet (needs sr2e 0.156.0+). `npm run validate` now fails an entry without one.

## 0.3.3 — 2026-11-11

### Fixed
- **Vehicle stats audit** (system docs/VEHICLE-AUDIT.md): the SV250, China Clipper and Arrow had misread stat lines.
  Body 5/5/4 and Armor 6/6/3 (the book prints "2 (6)", "1 (3)"); the SV250 and Clipper carry 150 passengers, not 350;
  autopilot in Autonav.

## 0.3.2 — 2026-10-16

### Fixed — every weapon checked against the book (pp.30–33)
- **Damage codes:** the book prints each code twice, the 1st-edition code and the SR2
  code in brackets ("4L1 (5L)"). Six weapons had the 1st-edition code: Tiffani Needler
  **5L**, Barton Arms Bracer and Gun Cane **6L**, Morrissey Élan **5L**, Morrissey
  Elite and Alta **9M** (they were 6M), Eichiro Hatamoto II **8S**.
- **Eichiro Hatamoto II** was wrong almost throughout: it's a single-shot (1 round)
  shotgun-pistol, concealability 6, 2.5 kg, 1,200¥ (was 5 rounds, 0.5 kg, 2,000¥), with
  shotgun ranges (10/20/50/100 m).
- **Barton Arms Bracer:** concealability 7, 0.3 kg. **Gun Cane:** 1 kg. **Raecor
  Sting:** 375¥.
- **Street Index:** every weapon had none (so it sold at list price on the street); each
  now has the printed index.
- With sr2e 0.104.3 or later, copies already in your world get the new damage, Hatamoto
  stats and ranges when it loads (unless you changed that stat). Prices and weights of
  copies you already own don't change.

## 0.3.1 — 2026-10-16

### Fixed
- **Yamaha Pulsar range brackets**: 5/10/12/15 m, the core book's Taser row (p.88; its entry is typed Taser, p.33), not 5/10/15/20. With sr2e 0.104.2 or later, copies already in your world are corrected automatically when it loads (unless you edited the range by hand).

## 0.3.0 — 2026-07-26

### Added
- Custom art for all 42 documents, replacing Foundry's stock icons:
  - designer armour as couture pieces on mannequins;
  - gadgets and DocWagon cards as glossy retail products;
  - concealed hold-out weapons with only a subtle tell;
  - the coffin-hotel lifestyle;
  - top-down tokens for the three high-speed airliners.

### Fixed
- Releases no longer package `.DS_Store` files.

## 0.2.0 — Real life

Completes the catalog — **42 items across 4 packs**, render-verified:
- **na-weapons** (10): the eight Killer Accessories holdouts plus the **Fichetti
  Executive Action** (3-round-burst light pistol) and **Yamaha Pulsar** (wireless
  capacitor-dart taser, 10S stun w/ Body-Test incapacitation).
- **na-armor** (16): Armanté / Mortimer of London / Vashon Island / Zoé.
- **na-gear** (13): 8 Sharper Image gadgets + a coffin-hotel lifestyle + the four
  DocWagon contract tiers (Basic 5k / Gold 25k / Platinum 50k / Super-Platinum
  100k ¥-per-year).
- **na-vehicles** (3): semiballistic / suborbital / HSCT transports.

The standalone `na-lifestyles` pack was dropped — its two items (coffin hotel,
DocWagon) live in `na-gear`. Remaining book content is setting/flavour and
facility infrastructure, out of scope. Requires sr2e ≥ 0.10.0.

## 0.1.0 — Street gear

First release: 35 items (weapons, armor, gear, transports).
