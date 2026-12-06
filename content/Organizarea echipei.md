---
title: "Organizarea echipei"
type: guide
category: general
status: published
publish: true
aliases:
  - "Structura echipei"
  - "Mediul de lucru"
tags:
  - ghid
  - general
  - status/published
summary: "Organigrama echipei BrickBot pe roluri și departamente, responsabilitățile fiecărui rol, spațiile fizice de lucru și platformele online folosite."
---

# Organizarea echipei

> [!info] Context rapid
> O echipă de robotică [[Termeni/FIRST Tech Challenge|FTC]] funcționează ca un mic startup tehnologic: avem departamente tehnice și non-tehnice, roluri clare și un mediu de lucru mixt (fizic și online).

## Cadru organizațional

```mermaid
flowchart TD
    TL(["Team Leader"]) --> CNT(["Coordonator Non-Tehnic"])
    TL --> CT(["Coordonator Tehnic"])

    CNT --> PR["Public Relations & Outreach"]
    CNT --> GF["Grafică, Foto & Portofoliu"]

    CT --> M3D["Mecanică & Proiectare 3D"]
    CT --> P["Programare"]
    CT --> DT["Driving Team"]

    R{{"Recrut"}} -.->|"evoluează în"| M["Membru"]
    R -.->|"sau"| V["Voluntar"]
```

### Roluri și responsabilități

| Rol | Responsabilități principale |
| --- | --- |
| **Team Leader** | Coordonează viziunea generală a echipei, calendarul sezonului, comunicarea cu mentorii/sponsorii și legătura dintre tehnic și non-tehnic. |
| **Coordonator Tehnic** | Supraveghează proiectarea 3D, construcția robotului, programarea și integrarea dintre subsisteme. |
| **Coordonator Non-Tehnic** | Coordonează activitățile de [[Termeni/Outreach|outreach]], PR, design grafic, sponsorizări și redactarea [[Termeni/Portofoliul Inginerului|Portofoliului Inginerului]]. |
| **Membru** | Participă activ la ședințe, își asumă sarcini clare într-unul sau mai multe departamente și reprezintă echipa la competiții. |
| **Recrut** | Membru nou aflat în perioada de învățare (parcurge ghidurile din wiki, participă la workshop-uri interne și ajută la sarcini ghidate). |
| **Voluntar** | Sprijină echipa punctual la evenimente, League Meet-uri sau activități de comunitate. |
| **Driving Team** | Echipa de teren din timpul meciurilor: **Driver 1** (șasiu), **Driver 2** (mecanisme), **Coach** (strategie și timp) și **Human Player** (elemente de joc din zona dedicată). |

---

## Mediul de lucru

```mermaid
flowchart TB
    Mediu["Mediul de lucru BrickBot"] --> Fizic["Fizic"]
    Mediu --> Online["Online"]
    Fizic --> Laborator["Laborator (atelier & 3D)"]
    Fizic --> Sala["Sală (teren FTC)"]
    Online --> WhatsApp["WhatsApp"]
    Online --> Meet["Google Meet"]
    Online --> Discord["Discord"]
    Online --> GitHub["GitHub"]
    Online --> Drive["Google Drive"]
    Online --> Onshape["Onshape"]
    Online --> Wiki["Obsidian / BrickDocs"]
```

### Fizic

Activitatea fizică a echipei se desfășoară în două spații distincte:
- **Laborator (Atelier)**: locul unde proiectăm, printăm 3D, asamblăm robotul, cablăm și depozităm piesele și uneltele.
- **Sală (Terenul FTC)**: spațiul unde este montat terenul oficial al sezonului; aici testăm autonomia, facem iterări pe teren și organizăm antrenamentele driverilor.

> [!warning] Reguli de siguranță și ordine în spațiul fizic
> - Poartă **ochelari de protecție** ori de câte ori folosești bormașina, polizorul, Dremel-ul sau tai piese.
> - Pune **fiecare unealtă și cutie de șuruburi la loc** la finalul sesiunii.
> - Păstrează **terenul curat** (fără șuruburi, șpan sau resturi pe dale, deoarece pot deteriora roțile și encoderele).

### Online

| Platformă | Descriere |
| --- | --- |
| 💬 **WhatsApp** | Canalul principal de comunicare. Aici se postează anunțuri și stabilim cele mai importante detalii. |
| 📹 **Google Meet** | Cele mai multe ședințe online aici se desfășoară. |
| 📁 **Google Drive** | În Drive-ul echipei se află materiale pentru PR, documente și poze organizate pe ani. Accesul se acordă pe bază de rol. |
| 💻 **GitHub** | Realizăm diverse proiecte, cum ar fi acest ghid sau codul robotului! |
| 🎮 **Discord** | Platforma unde (foarte des) au loc sesiuni de lucru împreună. Aici nu se organizează ședințe oficiale. |
| 📐 **Onshape** | Platforma cloud de [[Termeni/CAD|proiectare 3D]] în care modelăm robotul colaborativ (vezi [[Proiectare 3D/Ghid Onshape|Ghid Onshape]]). |
| 📚 **Obsidian / BrickDocs** | Baza noastră de cunoștințe internă (acest wiki) pentru onboarding și documentație. |

> [!tip] Onboarding digital pentru recruți
> În prima săptămână, cere coordonatorului tău acces pe **grupurile de WhatsApp**, pe **serverul de Discord**, în organizația **GitHub** (dacă mergi pe Programare) și în echipa **Onshape Education** (dacă mergi pe Proiectare 3D / Mecanică).

---

## Termeni cheie și legături

- [[Acasă|Înapoi la Acasă]]
- Concepte: [[Termeni/FIRST Tech Challenge|FIRST Tech Challenge]], [[Termeni/Outreach|Outreach]], [[Termeni/CAD|Proiectare 3D (CAD)]], [[Termeni/Onshape|Onshape]]
- Ghiduri pe departamente: [[Proiectare 3D/Ce este Proiectarea 3D|Proiectare 3D]], [[Mecanică și Electronică/Furnizori principali|Mecanică și Electronică]], [[Programare/Java|Programare]], [[Portofoliu și Jurizare/Portofoliu Non-Tehnic|Portofoliu Non-Tehnic]], [[Mentalitate de succes#Antrenamentul driverilor|Antrenamentul driverilor]]
