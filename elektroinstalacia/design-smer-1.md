---
name: "Smer 1: Čistý Rozvádzač (Precision & Clarity)"
version: "1.0.0"
colors:
  primary:
    value: "#0F2942"
    name: "Oravská Polnoc"
  accent:
    value: "#F59E0B"
    name: "Jantárová Iskra"
  accentHover:
    value: "#D97706"
    name: "Tmavý Jantár"
  surface:
    value: "#F8FAFC"
    name: "Čistý Sadrokartón"
  surfaceCard:
    value: "#FFFFFF"
    name: "Biela Izolácia"
  textPrimary:
    value: "#0F172A"
    name: "Grafitová"
  textSecondary:
    value: "#475569"
    name: "Bridlicová"
  border:
    value: "#E2E8F0"
    name: "Jemná Linka"
typography:
  heading:
    family: "Space Grotesk"
    weights: [600, 700]
  body:
    family: "Inter"
    weights: [400, 500, 600]
  scale:
    h1: "2.5rem"
    h2: "1.75rem"
    body: "1rem"
    small: "0.875rem"
spacing:
  unit: "4px"
  containerMax: "1200px"
  sectionPadding: "64px"
  cardPadding: "24px"
rounded:
  sm: "6px"
  md: "10px"
  lg: "16px"
components:
  buttonPrimary:
    background: "{colors.accent.value}"
    text: "#0F172A"
    radius: "{rounded.md}"
  card:
    background: "{colors.surfaceCard.value}"
    border: "1px solid {colors.border.value}"
    radius: "{rounded.lg}"
---

## Overview & Brand Style
Smer **Čistý Rozvádzač** stavia na technickej presnosti, poriadku a vizuálnom pokoji. Pre majiteľa domu na hornej Orave komunikuje, že elektroinštalácia bude urobená systematicky, čisto a s jasnou dokumentáciou – presne ako vzorovo zapojený rozvádzač.

## Logo & Brand Guidelines
- **Symbol:** Geometrická línia strechy domu plynule prechádzajúca do čistého elektrického obvodu a spojovacieho bodu (konektora). Vyhýba sa agresívnym klišé bleskom.
- **Ochranná zóna:** Minimálne `0.5x` výšky symbolu okolo celého loga.
- **Farebné varianty:** Plnofarebné na svetlom podklade (`#0F2942` + `#F59E0B`), inverzné na tmavom podklade (`#FFFFFF` + `#F59E0B`), monochromatické pre pečiatky a gravírovanie.

## Color System
- **Oravská Polnoc (`#0F2942`):** Hlavná farba dôvery a odbornosti. Kontrast s bielym textom `#FFFFFF` je `14.1:1` (WCAG AAA).
- **Jantárová Iskra (`#F59E0B`):** Akcent pre energiu, svetlo a hlavné CTA tlačidlá (s tmavým textom `#0F172A` dosahuje kontrast `9.4:1`, WCAG AAA).
- **Čistý Sadrokartón (`#F8FAFC`):** Vzdušné pozadie, ktoré necháva vyniknúť fotky čistej práce a orientačné cenníky.

## Typography
- **Nadpisy & Logotyp (`Space Grotesk`):** Moderný geometrický font s technickým charakterom, ktorý pôsobí ľudsky a čisto.
- **Texty & Cenníky (`Inter`):** Maximálna čitateľnosť pre orientačné rozpočty a vysvetlenia bez žargónu.

## Spacing & Layout
- Veľkorysé biele priestory (`64px` medzi sekciami), jasná mriežka a ostré, ale jemne zaoblené karty (`10px`–`16px`) pre prehľadnosť.
