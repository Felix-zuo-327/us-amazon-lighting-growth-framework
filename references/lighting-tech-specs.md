# Lighting Tech Specs

## Purpose

This reference maps lighting technical specifications to Amazon listing decisions. Use it to judge whether spec claims are credible, identify which specs matter for conversion in each sub-category, and catch common spec-related return triggers.

## Core Specifications

### CRI (Color Rendering Index)

What it is:
- Measures how accurately a light source renders colors compared to natural light
- Scale: 0-100, where 100 = perfect color rendering

Tiers and positioning:
- CRI 80: baseline acceptable for most residential lighting. Not a differentiator.
- CRI 90+: genuine differentiator for vanity, kitchen, closet, retail display. Worth featuring in title and bullets.
- CRI 95+: premium positioning. Relevant for art lighting, photography, high-end residential. Small audience but high willingness to pay.

When CRI matters for conversion:
- Vanity / bathroom lighting: HIGH — shoppers apply makeup, check skin tone
- Kitchen: MEDIUM-HIGH — food appearance, cooking color judgment
- Living room / bedroom: LOW — ambiance matters more than color accuracy
- Garage / shop: LOW — function and brightness dominate
- Outdoor: VERY LOW — rarely a decision factor

Listing guidance:
- CRI 90+ in title for vanity, kitchen, and closet lights
- CRI 80 does not need to be in the title — it is the default expectation
- Do not feature CRI at all for garage, outdoor, or utility lighting
- In A+ content, use a before/after comparison photo showing color rendering difference

### CCT (Correlated Color Temperature)

What it is:
- Measures the color appearance of white light
- Measured in Kelvin (K)

Common values and their room fit:
- 2700K (Soft White / Warm): living room, bedroom, dining room. Cozy, residential feel. Most popular for general home use.
- 3000K (Warm White): kitchen, bathroom, hallways. Slightly brighter feel while still warm. Second most popular residential CCT.
- 3500K (Neutral White): transitional spaces, offices, kitchens that want a clean-but-not-cold feel. Less common in residential, growing in popularity.
- 4000K (Cool White): kitchen workspaces, laundry, garage, commercial. Productive feel. Can feel "sterile" in living spaces.
- 5000K (Daylight): garage, shop, craft rooms, security lighting, task lighting. Maximum visibility. Too harsh for most residential living spaces.
- 6500K (Bright Daylight): very specialized — grow lights, some security applications. Rarely appropriate for interior residential use.

Variant strategy:
- CCT is the #1 variant axis for residential lighting. Offering 2700K/3000K/4000K/5000K as a variant family is standard.
- Multi-CCT / selectable color temperature (e.g., "5 CCT in 1") is a growing differentiator. Good for 流量款 positioning because it reduces shopper decision friction.
- If only offering one CCT, 3000K is the safest default for residential. 5000K is safest for utility/garage.

Common return trigger:
- "Too yellow" (buyer expected 4000K, got 2700K) or "Too blue/cold" (expected warm, got 5000K)
- Solution: clear CCT visualization in images, real-room photos at each CCT setting

### Lumens and Wattage

What it is:
- Lumens: total light output (what the buyer cares about)
- Watts: power consumption (what used to be the primary metric for incandescent)
- Lumens-per-watt (lm/W): efficiency metric

Key thresholds:
- 60W equivalent: ~800 lumens
- 75W equivalent: ~1,100 lumens
- 100W equivalent: ~1,600 lumens

For recessed lighting (per fixture):
- 4-inch can: 600-800 lumens typical
- 6-inch can: 900-1,200 lumens typical
- Higher lumens available for commercial/high-ceiling

Conversion impact:
- Buyers still think in watts, not lumens. Always include "XX watt equivalent" in title and bullets.
- Over-claiming lumens is a major source of returns: "Not as bright as described"
- Efficiency (lm/W > 100) is a selling point for energy-conscious buyers but not a primary driver

### Beam Angle

What it is:
- The angle of the light cone from the fixture

Categories:
- Narrow spot: 10-15° — accent lighting, artwork, display
- Medium spot: 25-40° — task lighting, focused areas
- Flood: 60-120° — general room lighting, most residential use

When it matters:
- Recessed / track: CRITICAL — wrong beam angle = wrong light distribution
- Flush mount / pendant: LOW — these provide general diffused light
- Outdoor flood: MEDIUM — coverage area matters

Return trigger:
- "Spotlight effect" when buyer wanted flood
- "Too dim" when buyer chose narrow beam expecting whole-room coverage

### Dimmer Compatibility

This is the #1 source of 1-star reviews in residential lighting.

Key dimmer types:
- TRIAC (leading edge): most common in US homes, works with most incandescent dimmers
- ELV (trailing edge / electronic low voltage): smoother dimming, less common
- 0-10V: commercial/professional applications
- Smart dimmer: varies by protocol

What must be in the listing:
- "Dimmable" or "Non-dimmable" — must be unambiguous
- If dimmable: compatible dimmer types
- Recommended dimmer brands/models (Lutron, Leviton are the standard reference)
- Maximum number of fixtures per dimmer circuit

Common issues:
- Flickering at low dim levels
- Buzzing / humming
- "Dimmable" but only dims to 20%, not smoothly to near-off
- Incompatibility with existing dimmer causing the light to strobe

### Smart Home Integration

Protocols:
- WiFi (2.4GHz): most common, no hub needed, but adds to network congestion
- Zigbee: requires hub (SmartThings, Philips Hue bridge), lower power, reliable mesh
- Z-Wave: requires hub, longer range, less common for lighting
- Matter/Thread: newest standard, promises cross-ecosystem compatibility, still early adoption
- Bluetooth: limited range, typically for direct phone control only

Listing requirements for smart lighting:
- Specify exact protocol
- State hub requirements explicitly
- List compatible ecosystems (Alexa, Google Home, Apple HomeKit, SmartThings)
- Note WiFi band (2.4GHz only vs dual-band) — many smart devices fail on 5GHz networks

### IP Rating

Format: IP[first digit][second digit]
- First digit: dust protection (0-6)
- Second digit: water protection (0-9)

Common ratings for lighting:
- IP20: indoor only, no moisture protection. Standard for interior fixtures.
- IP44: splash-proof. Covered outdoor areas, bathrooms (not in shower).
- IP54: dust-protected, splash-proof. General outdoor use.
- IP65: dust-tight, water jet protected. Exposed outdoor, landscape lighting.
- IP67: dust-tight, temporary submersion. In-ground, pool-adjacent.
- IP68: dust-tight, continuous submersion. Underwater (pool lights, fountain lights).

US location ratings (NEC code):
- Dry location: IP20+
- Damp location (covered porch, bathroom): IP44+ and damp-rated listing
- Wet location (open outdoor, shower): IP65+ and wet-rated listing

### IC Rating

What it is:
- IC (Insulation Contact) rated: fixture can be in direct contact with ceiling insulation
- Non-IC: requires clearance from insulation (minimum 3 inches)

Why it matters on Amazon:
- Most US homes have insulated attics
- Non-IC fixtures installed against insulation are a fire hazard
- IC rating should be prominently stated for all recessed fixtures
- Missing IC information triggers building-code-aware buyers to skip the listing

## Certifications

### Priority Hierarchy

1. **UL or ETL listing** — near-mandatory for US Amazon lighting. Amazon can suppress listings without it. Buyers check for safety.
2. **Energy Star** — enables utility rebate messaging. Growing importance for energy-conscious buyers.
3. **Title 24 / JA8** — mandatory for new construction in California. CA is ~12% of US population.
4. **DLC (DesignLights Consortium)** — required for commercial buyers seeking utility rebates. DLC Standard vs DLC Premium.
5. **FCC Part 15** — required for any RF-emitting device (smart/wireless lighting).
6. **California Prop 65** — warning label requirement for products containing lead, mercury, or other listed chemicals. Missing = legal liability.
7. **Dark Sky Certified** — for outdoor fixtures. Growing importance as municipalities mandate dark-sky compliance.
8. **ADA Compliance** — for wall-mounted fixtures in commercial/hospitality (protrusion limits).

### Listing Strategy

- UL/ETL: must appear in bullets and A+ content. Logo in image if possible.
- Energy Star: title or first bullet for applicable categories. Enables "qualifies for rebate" messaging.
- Title 24: create a Title 24 compliant variant or call-out for California builders.
- DLC: separate B2B messaging track. Not relevant for typical residential consumer.
- Prop 65: include warning as required. Do not ignore — legal exposure.

## Common Spec-Related Return Triggers

| Issue | Root Cause | Prevention |
|-------|-----------|-----------|
| "Not as bright as described" | Over-claimed lumens or wrong beam angle expectation | Accurate lumen specs, real-room photos showing light output |
| "Doesn't work with my dimmer" | Missing compatibility info or incompatible driver | Dimmer compatibility list in bullets, recommended dimmer models |
| "Wrong color / too yellow / too blue" | CCT mismatch or no CCT visualization | Real-room photos at each CCT, clear labeling |
| "Flickers / buzzes" | Dimmer incompatibility or cheap driver | Quality driver, dimmer compatibility testing, Q&A responses |
| "Doesn't fit my ceiling box" | Junction box type or housing size mismatch | Exact dimensions, junction box compatibility in bullets |
| "Won't connect to WiFi" | 5GHz network issue or protocol confusion | WiFi band specification, setup guide, troubleshooting in A+ |
| "Too hot / overheating" | Inadequate heat dissipation or IC rating mismatch | Thermal management specs, IC rating clarity |
| "Dead on arrival" | Driver failure, shipping damage | Quality control emphasis, proper packaging |

## Spec-to-Conversion Mapping by Sub-Category

### Recessed / Can Lights
Primary specs: size (4"/6"), lumens, CCT, IC rating, dimmer compatibility, wet/damp rating
Secondary specs: CRI, beam angle, trim style, housing depth

### Flush Mount / Semi-Flush
Primary specs: diameter, lumens, CCT
Secondary specs: CRI, dimmability, height clearance

### Vanity / Bath Bars
Primary specs: CRI (must be 90+), CCT (3000K ideal), dimmability, ADA compliance (if applicable)
Secondary specs: lumens, finish, UL damp rating

### Under-Cabinet
Primary specs: length, CCT, linkability, hardwire vs plug-in
Secondary specs: CRI, dimmability, profile height

### Outdoor / Landscape
Primary specs: IP rating, lumens, voltage (line vs low-voltage), wet rating
Secondary specs: CCT, photocell/motion sensor, dark sky compliance

### Smart Bulbs / Fixtures
Primary specs: protocol (WiFi/Zigbee/Matter), ecosystem compatibility, CCT range, dimming range
Secondary specs: lumens, CRI, app features, group control capability
