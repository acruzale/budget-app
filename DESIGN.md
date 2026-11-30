---
name: Flow
description: A private CHF budget kept like a small forest garden; pine ground, cream ink, chunky pastel tiles.
colors:
  pine-night: "#13281d"
  moss-card: "#1f3d2d"
  moss-raised: "#2a4c39"
  pine: "#2f6b45"
  deep-pine: "#1d3a2a"
  cream: "#f4ecdb"
  paper-white: "#fffaf0"
  paper-line: "#e3d8c0"
  sage-mist: "#bcd0c0"
  butter: "#f3dc8f"
  butter-ink: "#3a2f0c"
  coral: "#ff9a85"
  coral-ink: "#3a140c"
  mint: "#a8e0b4"
  honey: "#f3c46b"
  bark-ink: "#2b2a22"
  bark-muted: "#565e52"
  paper-coral: "#b8402e"
  paper-mint: "#2f7a4a"
  paper-honey: "#7a5200"
  plan-spend: "#ff9d6c"
  plan-goals: "#c9a7ff"
  plan-free: "#62d6a4"
typography:
  display:
    fontFamily: "Fredoka, Nunito, sans-serif"
    fontSize: "32px"
    fontWeight: 600
    lineHeight: 1.05
    letterSpacing: "0"
  headline:
    fontFamily: "Fredoka, Nunito, sans-serif"
    fontSize: "20px"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "0"
  figure:
    fontFamily: "Fredoka, Nunito, sans-serif"
    fontSize: "23px"
    fontWeight: 600
    lineHeight: 1.15
    fontFeature: "tnum"
  body:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1.4
    fontFeature: "tnum"
  label:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "12.5px"
    fontWeight: 800
    lineHeight: 1.3
  nav-label:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "11.5px"
    fontWeight: 800
rounded:
  tile-sm: "11px"
  control: "16px"
  pill-btn: "20px"
  tile-lg: "22px"
  nav: "26px"
  card: "28px"
  sheet: "32px"
  round: "99px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "14px"
  gutter: "16px"
  card: "20px"
components:
  button-quick:
    backgroundColor: "{colors.butter}"
    textColor: "{colors.butter-ink}"
    typography: "{typography.headline}"
    rounded: "{rounded.control}"
    padding: "10px 14px"
  button-pill:
    backgroundColor: "#ffffff0f"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
    padding: "10px 14px"
  button-primary:
    backgroundColor: "{colors.pine}"
    textColor: "{colors.cream}"
    rounded: "{rounded.pill-btn}"
    padding: "14px"
  button-danger:
    backgroundColor: "#ffffff12"
    textColor: "{colors.coral}"
    rounded: "{rounded.pill-btn}"
    padding: "14px"
  icon-button:
    backgroundColor: "#ffffff12"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
  segmented-on:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.deep-pine}"
    rounded: "{rounded.round}"
  chip-on:
    backgroundColor: "{colors.pine}"
    textColor: "{colors.cream}"
    rounded: "{rounded.round}"
    padding: "8px 14px"
  card:
    backgroundColor: "{colors.moss-card}"
    textColor: "{colors.cream}"
    rounded: "{rounded.card}"
    padding: "{spacing.card}"
  sheet:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.bark-ink}"
    rounded: "{rounded.sheet}"
  input:
    backgroundColor: "{colors.moss-raised}"
    textColor: "{colors.cream}"
    rounded: "{rounded.control}"
  input-paper:
    backgroundColor: "{colors.paper-white}"
    textColor: "{colors.bark-ink}"
    rounded: "{rounded.control}"
  category-tile:
    textColor: "{colors.bark-ink}"
    rounded: "{rounded.control}"
    size: "46px"
  category-tile-large:
    textColor: "{colors.bark-ink}"
    rounded: "{rounded.tile-lg}"
    size: "64px"
  tab-bar:
    backgroundColor: "{colors.cream}"
    textColor: "#4f5c52"
    typography: "{typography.nav-label}"
    rounded: "{rounded.nav}"
    padding: "6px"
  speech-bubble:
    backgroundColor: "{colors.cream}"
    textColor: "{colors.bark-ink}"
    padding: "9px 13px"
  count-badge:
    backgroundColor: "{colors.coral}"
    textColor: "{colors.coral-ink}"
    rounded: "{rounded.round}"
    padding: "1px 7px"
---

# Design System: Flow

## Overview

**Creative North Star: "The Pocket Garden"**

Flow is a budget kept like a small garden at dusk. The ground is deep pine, the ink is warm cream, and everything the owner touches is a soft, chunky, rounded object: butter and pine buttons with a pressed bottom lip, pastel category tiles with dark-outlined illustrations, cream paper sheets that slide up for logging. Two characters live here and never share a screen: Mochi, a calico cat who peeks over the Activity calendar and says one line about the month, and a potted monstera with a face that sits in every other header.

Density is phone-first and calm: one 560px column, generous 28px card corners, few lines. Numbers are set large in Fredoka so Spent, Income and Balance read at a glance; everything else is Nunito at heavy weights so small text stays legible on dark green. Watercolour branches with peach flowers sway slowly at the screen edges, behind content, as ambient life rather than decoration to read.

The world rejects the grey fintech card dashboard: no cool greys, no thin hairline tables, no glassy blur, no sterile line icons for categories.

**Key Characteristics:**
- Two surfaces: dark pine ground for reading, cream paper sheets for doing.
- Chunky, tactile controls with an inset bottom lip instead of drop shadows.
- Category identity carried by pastel tiles with dark-outlined illustrated icons.
- Fredoka for headings and figures, Nunito for everything else.
- Living edges: swaying branches, a bobbing monstera, a mood-driven cat.

## Colors

A warm dusk palette: deep pine greens, cream paper, and three soft signal pastels (butter, coral, mint) that each own one meaning.

### Primary
- **Butter** (butter): the single primary action on the dark ground, Quick log, plus focus rings and text selection. Ink on butter is always Butter Ink (butter-ink).
- **Pine** (pine): the owner's brand green. Primary buttons, the active chip, the "on" switch, the Income segment, and the primary accent inside cream sheets (where it replaces butter).

### Secondary
- **Coral** (coral): spending, over-budget, the review count badge, the Expense segment, destructive text. On cream paper it deepens to Paper Coral (paper-coral) for contrast.
- **Mint** (mint): income and healthy budgets. On cream paper it deepens to Paper Mint (paper-mint).
- **Honey** (honey): "nearly there" budget warnings (85% of plan or more). On paper it deepens to Paper Honey (paper-honey).

### Tertiary
- **Plan bar trio** (plan-spend, plan-goals, plan-free): the Budget page's stacked plan bar and its legend dots only: spending, goals, free to spend.
- **Category pastels**: each category's own colour mixed 42% into cream to fill its tile. These are data, owned by the category, not system tokens.

### Neutral
- **Pine Night** (pine-night): the page ground.
- **Moss Card** (moss-card): cards, at 95% opacity so swaying branches ghost through faintly.
- **Moss Raised** (moss-raised): inputs and inset surfaces on the dark ground.
- **Deep Pine** (deep-pine): ink on cream controls (active segment, today cell), the outline stroke of the monstera.
- **Cream** (cream): primary text on dark, sheet background, tab bar, speech bubble.
- **Sage Mist** (sage-mist): secondary text on dark, month nav, placeholders.
- **Paper White** (paper-white) and **Paper Line** (paper-line): fields, chips and their 2px borders inside cream sheets.
- **Bark Ink** (bark-ink) and **Bark Muted** (bark-muted): text on cream; Bark Ink is also the outline stroke of every category illustration.
- Hairlines on dark are translucent white (#ffffff17 to #ffffff22), never grey.

### Named Rules
**The One Meaning Rule.** Coral means money out or over, mint means money in or fine, honey means close to the line. Never use them decoratively.

**The Paper Remap Rule.** Inside a cream sheet every signal colour swaps to its deep paper twin and pine takes over butter's role. The variable names stay the same; the sheet redefines them.

**The Butter Is Rare Rule.** Butter marks one action per screen (Quick log on Activity) plus focus and selection. A second butter button is a bug.

## Typography

**Display Font:** Fredoka (with Nunito, sans-serif)
**Body Font:** Nunito (with system-ui, sans-serif)

**Character:** Fredoka's round terminals make headings and money figures feel friendly and toy-like; Nunito at 600 to 800 keeps small UI text sturdy on dark green. All figures use tabular numerals.

### Hierarchy
- **Display** (Fredoka 600, 32px, 1.05): page titles in the header (Activity, Budget, Bills).
- **Headline** (Fredoka 600, 20px): card titles, category names in rows; also the Quick log label (16px) and primary buttons (18px).
- **Figure** (Fredoka 600, 23px, 1.15): Spent / Income / Balance and tri-column totals; the log form amount (22px currency, larger input).
- **Body** (Nunito 600 to 700, 15px, 1.4): row details, sheet copy, field values (700).
- **Label** (Nunito 800, 12.5px): field labels, segmented control and chip text (14px); speech bubble 13.5px/1.3. Small captions under figures and in rows are Nunito 600, 12.5px, in sage mist. Quick log tile names are Fredoka 500, 11.5px.
- **Nav label** (Nunito 800, 11.5px): tab bar labels under 26px icons.

### Named Rules
**The Round Numbers Rule.** Every money figure the owner reads at a glance is Fredoka; every word around it is Nunito. Never set amounts in Nunito at headline size or labels in Fredoka.

**The Heavy Small Rule.** Small text on pine ground is never lighter than 600: captions at 600, labels, chips, nav and badges at 800. Light weights do not survive dark green.

## Layout

A single centred column, max 560px, with a 16px side gutter, built for a 390px phone. The header holds the month nav (Nunito 800, 14px, with chevrons) above the Display title, utilities top-right as 46px rounded icon buttons, and the monstera (76x90px) pinned top-right on every tab except Activity. A Week / Month / Year segmented control sits under the title.

Rhythm is loose and even: 6px gaps inside action rows, 8px in header rows, 14px between action row and content, 18px between summary figures, 20px card padding. The bottom has 120px of clearance for the floating tab bar. Sheets are full-width up to 560px, anchored to the bottom with a drag handle. The Quick log category grid is 4 equal columns with 14px row and 6px column gaps.

Branches sit fixed behind content (z-index 0) at the column's outer edges, clamped to at most 330px from centre so they frame the column on wide screens instead of drifting to the window edge.

## Elevation & Depth

Depth is tonal and tactile, not shadowed. Cards separate from the ground by a lighter moss fill and a 1.5px translucent white border. Pressable things carry an inset bottom lip that reads as a thick, squishy object. Exactly one real drop shadow exists: under the floating cream tab bar.

### Shadow Vocabulary
- **Pressed lip, small** (`box-shadow: inset 0 -4px 0 #00000018`): Quick log and other butter pills; category tiles use `#00000014`.
- **Pressed lip, large** (`box-shadow: inset 0 -5px 0 #00000026`): pine primary buttons.
- **Floating nav** (`box-shadow: 0 12px 28px -10px #000`): the tab bar only.
- **Switch knob** (`box-shadow: 0 1px 3px #0003`): the toggle thumb only.

### Named Rules
**The Squish Rule.** Raised means an inset bottom lip on the object itself, never an outer drop shadow. The tab bar is the single floating exception.

## Shapes

Everything is generously rounded, scaled to size: 11px on 30px row tiles, 16px on controls, fields and 46px tiles, 20px on primary buttons and tinted rows, 22px on 64px Quick log tiles, 26px on the tab bar, 28px on cards, 32px on sheet tops, full pills for segmented controls, chips, badges and switches. Borders are thick for the scale (1.5px on dark, 2px on paper). The speech bubble is the one asymmetric shape: 16px corners with a 6px tail corner at bottom-right, pointing at Mochi. The "add category" tile is the one dashed outline (2px dashed). Illustrations use a 2.4px dark round-joined stroke on 48px artwork.

## Components

### Buttons
Chunky, rounded, a little squishy.
- **Shape:** rounded-rectangle, not full pills (16px for pills, 20px for primary).
- **Quick log:** butter fill, butter-ink text in Fredoka 600 16px, a bolt icon, flexes to take the widest slot in the action row, small pressed lip.
- **Pill (secondary):** translucent white fill (#ffffff0f), 1.5px #ffffff22 border, Nunito 800, optional coral count badge.
- **Primary (save, confirm):** pine fill, cream text in Fredoka 600 18px, 14px padding, large pressed lip.
- **Danger:** translucent fill, coral text, no lip; on paper a warm #efe6d2 fill.
- **Focus:** 2px butter outline at 2px offset (pine inside sheets).

### Segmented control and chips
- **Segmented:** full-pill track (#ffffff10, 1.5px border); the active segment is a cream pill with deep pine text. In the log form the Expense segment turns coral and Income turns pine. On paper the track is #e7ddc7 and the active segment pine.
- **Chips:** Nunito 800 14px, 8px 14px padding, 2px border; active chip is solid pine with cream text.

### Cards / Containers
- **Corner Style:** 28px.
- **Background:** moss card at 95% opacity.
- **Shadow Strategy:** none; tonal plus border (see Elevation).
- **Border:** 1.5px #ffffff14.
- **Internal Padding:** 20px.

### Inputs / Fields
- **Style:** moss-raised fill on dark, paper-white on cream; 2px hairline border; 16px radius; Nunito 700. Native select arrows and date pickers are replaced with round-capped chevron and calendar glyphs drawn in sage mist (bark muted on paper).
- **Focus:** border turns butter (pine inside sheets).
- **Switch:** 46x28 pill, warm #d9cfb9 off, pine on, white 22px knob.

### Navigation
- **Tab bar:** floating cream pill (26px radius, 6px padding) fixed at the bottom with the single drop shadow. Five tabs: Activity, Flow, Bills, Budget, Savings, each a 26px round-capped 2.2px stroke icon over an 11.5px Nunito 800 label in #4f5c52. Active tab gets a soft pine wash (#2f6b451f) and deep pine text.
- **Header icon buttons:** 46px, 16px radius, translucent fill, 20px stroke icons; active state is butter.

### Category Tile (signature)
A pastel rounded square (46px rows, 64px Quick log grid, 30px compact) filled with the category colour mixed 42% into cream, a faint dark 1.5 to 2px border, a pressed lip, and a dark-outlined illustration in pastel fills (groceries basket, tram, house, palette, ticket and so on). Categories without an illustration fall back to their emoji. Transaction rows pair a tile with the category name in Fredoka and details in small Nunito.

### Mochi and the speech bubble (signature)
The calico cat (100x56) peeks over the top-right edge of the Activity calendar card in one of four moods (happy, calm, worried, mad). Happy bobs. A cream speech bubble on the card names the verdict, with the key phrase coloured by mood: paper mint (happy), paper honey (worried), paper coral (mad). Mochi appears only on Activity and the sign-in card.

### Monstera
A potted monstera with blush cheeks and a smile, 76x90 in headers and 64x76 in the Quick log sheet, bobbing on a 3s ease-in-out loop. It never appears with Mochi.

### Cream Sheet
Bottom sheets are cream paper: 32px top corners, a #cfc4ad drag handle, slide up 30px over 0.28s on cubic-bezier(.2,.8,.2,1). All variables are remapped to the paper palette inside.

## Do's and Don'ts

### Do:
- **Do** keep reading surfaces on pine night with moss cards, and put every logging or editing task on a cream paper sheet.
- **Do** give every category a pastel tile with a dark-outlined illustration (2.4px stroke) or its emoji.
- **Do** set money figures in Fredoka 600 with tabular numerals, and colour them only by meaning: coral out, mint in.
- **Do** make pressable objects feel thick with an inset bottom lip (inset 0 -4px or -5px).
- **Do** keep motion ambient and slow: branches sway 7 to 9s, monstera and happy Mochi bob 3s, and all of it stops under prefers-reduced-motion.
- **Do** use the monstera in headers and Mochi on Activity, never both on one screen.

### Don't:
- **Don't** use grey surfaces, thin hairline tables or blurred glass; this is not a fintech card dashboard.
- **Don't** add outer drop shadows to cards or buttons; the floating tab bar is the only one.
- **Don't** use butter for more than one action per screen.
- **Don't** use coral, mint or honey as decoration.
- **Don't** set small text on the dark ground lighter than weight 600.
