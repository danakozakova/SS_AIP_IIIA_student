---
name: "Smer 3: Bezpečný Štandard (Bold & Trustworthy)"
version: "1.0.0"
colors:
  primary:
    value: "#1E293B"
    name: "Bridlicová Oceľ"
  accent:
    value: "#EA580C"
    name: "Medený Vodič"
  secondary:
    value: "#0284C7"
    name: "Revízna Modrá"
  surface:
    value: "#F4F4F5"
    name: "Betónový Základ"
  surfaceCard:
    value: "#FFFFFF"
    name: "Čistá Plocha"
  textPrimary:
    value: "#18181B"
    name: "Tuhý Grafit"
  textSecondary:
    value: "#52525B"
    name: "Technická Sivá"
  border:
    value: "#D4D4D8"
    name: "Ostrý Rám"
typography:
  heading:
    family: "Outfit"
    weights: [600, 700, 800]
  body:
    family: "IBM Plex Sans"
    weights: [400, 500, 600]
  scale:
    h1: "2.625rem"
    h2: "1.75rem"
    body: "1rem"
    small: "0.875rem"
spacing:
  unit: "4px"
  containerMax: "1200px"
  sectionPadding: "64px"
  cardPadding: "24px"
rounded:
  sm: "4px"
  md: "6px"
  lg: "10px"
components:
  buttonPrimary:
    background: "{colors.accent.value}"
    text: "#FFFFFF"
    radius: "{rounded.md}"
  card:
    background: "{colors.surfaceCard.value}"
    border: "1px solid {colors.border.value}"
    radius: "{rounded.lg}"
---

## Overview & Brand Style
Smer **Bezpečný Štandard** komunikuje pevnosť, odbornosť, vyhlášku a revíznu istotu. Je navrhnutý tak, aby pôsobil nezameniteľne na pracovnej dodávke, montážnom odeve aj v hlavičke webu pri akútnych poruchách a novostavbách.

## Logo & Brand Guidelines
- **Symbol:** Pevný ochranný hexagón (štít/matica) s čistým výrezom v tvare štylizovaného „E“ / zástrčky a iskry v negatívnom priestore. Symbolizuje uzemnenie, ochranu domu a certifikovanú prácu.
- **Ochranná zóna:** Minimálne `0.5x` výšky hexagónu okolo loga.
- **Farebné varianty:** Antracitovo-medený znak na bielom podklade, biely/medený znak na tmavom antracite (`#1E293B`), vysoko kontrastná verzia pre polep auta.

## Color System
- **Bridlicová Oceľ (`#1E293B`):** Stabilný technický základ. Kontrast s bielym textom `#FFFFFF` je `14.6:1` (WCAG AAA).
- **Medený Vodič (`#EA580C`):** Farba pravej medi, energie a rýchlej reakcie pri poruchách. Kontrast s bielym textom pre veľké tlačidlá a nadpisy je silný a výrazný (pre bežný malý text použiť `#C2410C` s kontrastom `5.1:1`, WCAG AA).
- **Revízna Modrá (`#0284C7`):** Doplnková farba pre revízne správy, záruky a informačné odznaky.

## Typography
- **Nadpisy & Logotyp (`Outfit`):** Sebavedomý, pevný a moderný font s výbornou čitateľnosťou z diaľky (dodávka, bannery).
- **Texty (`IBM Plex Sans`):** Technicky čistý, dôveryhodný font s výbornou čitateľnosťou pre orientačné ceny a technické detaily vysvetlené ľudsky.

## Spacing & Layout
- Pevná štruktúra, ostrejšie zaoblenia (`6px`–`10px`), vysoký kontrast pri kontaktnom čísle a rýchlych CTA tlačidlách.
