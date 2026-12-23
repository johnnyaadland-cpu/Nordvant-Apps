# ⚓ Net Day Planner

**Maritim planlegger for notvask og inspeksjoner**  
*Nordvant Maritime Technology*

Net Day Planner er en responsiv nettapp som hjelper mannskap med å anslå hvor mange nøter som kan vaskes i løpet av en arbeidsdag. Planleggeren tar hensyn til seiling, arbeidstid, dagslys, notstørrelse, begroing, vær, inspeksjoner og andre praktiske forhold.

> **Status:** Beregnings- og planleggingsverktøy under utvikling. Estimatene må kalibreres mot egne erfaringstall og kontrolleres før de brukes til operativ planlegging.

## Forhåndsvisning

Illustrative forhåndsvisninger basert på appens design. Disse er **ikke faktiske nettleserskjermbilder**; tall og vaskerekkefølge er eksempelinnhold.

### PC

![Forhåndsvisning av Net Day Planner på PC](assets/Net-Day-Planner-PC.png)

### Mobil

<img src="assets/Net-Day-Planner-mobil.png" alt="Forhåndsvisning av Net Day Planner på mobil" width="390">

## Funksjoner

- **Dagsplanlegging:** avreise, seiling, arbeidstid, overtid, pauser og forsinkelser.
- **Lokalitet og nøter:** nottype, ringstørrelse, dybde, antall nøter og tomme nøter.
- **Vaskeforhold:** begroing, nottilstand, rensefisk, vær og strøm.
- **Inspeksjoner:** innvendig, utvendig eller kombinert inspeksjon med tidsestimat etter antall spylere og notstørrelse.
- **Vaskerekkefølge:** inspeksjon legges etter vask av den aktuelle noten, før flytting til neste.
- **Lysbegrensninger:** nøter med fisk planlegges i dagslys; tomme nøter kan vaskes og inspiseres i mørket.
- **Resultatpanel:** estimert antall nøter, vasket areal, tidsbruk, hjemkomst og en grafisk oversikt over arbeidsdagen.
- **Tilpasning:** norsk/engelsk språkvalg, lys/mørk modus og avansert kalibrering.
- **Responsivt design:** tilpasset PC og mobil.

## Kom i gang

1. Last ned `index.html` fra dette prosjektet.
2. Åpne filen i en moderne nettleser.
3. Fyll inn arbeidsdag, lokalitet, vaskeforhold og eventuelle inspeksjoner.
4. Les resultatene og kontroller vaskerekkefølgen og lysbegrensningene.
5. Juster kalibreringen til mannskapets faktiske erfaringer.

Appen er laget som en selvstendig HTML-fil med innebygd CSS, JavaScript og grafiske elementer. Den trenger ingen separat server for lokal bruk.

## Inspeksjoner og lys

Referansetidene nedenfor gjelder en not med **200 m omkrets og 35 m dybde**. Tidsestimatet skaleres etter notareal.

| Inspeksjon | 1 spyler | 2 spylere |
|---|---:|---:|
| Kun innvendig | 40 min | 20 min |
| Innvendig + utvendig | 70 min | 35 min |
| Kun utvendig | 30 min | 30 min* |

\* To spylere utvendig er kun et alternativ for nedsenkede merder.

Inspeksjon gjennomføres **etter vask av samme not**. Hele vask- og inspeksjonsjobben må få plass innenfor det aktuelle tidsvinduet. For nøter med fisk kreves dagslys; for tomme nøter er arbeid i mørket tillatt i planleggeren.

## Prosjektfiler

```text
.
├── index.html           # Selve appen
├── README.md            # Prosjektbeskrivelse
├── preview-desktop.png  # Illustrativ PC-forhåndsvisning
└── preview-mobile.png   # Illustrativ mobilforhåndsvisning
```

## Begrensninger

- Resultatene er **estimater**, ikke garantier for kapasitet eller ferdigstillelse.
- Tidslinjen viser planlagte tidsvinduer og vaskerekkefølge, ikke eksakte start- og sluttider for hver not.
- Bestilte inspeksjoner fordeles automatisk på nøter i beregningen; appen lar foreløpig ikke brukeren knytte hver inspeksjon til et bestemt merdnummer.
- Forhold som sikkerhet, lokale driftsprosedyrer, biologiske hensyn og kundekrav må vurderes separat.
- Løsningen bør testes grundig med realistiske arbeidsdager før operativ bruk.

## Videre utvikling

Aktuelle forbedringer er å knytte inspeksjoner til bestemte merder, vise mer nøyaktige start-/sluttider per not og sammenligne beregnet med faktisk tidsbruk for bedre kalibrering.

## Design og grafikk

Nordvant-logoen er levert av prosjektets eier. Den illustrative merdgrafikken i appen er generert med Microsoft Copilot.

**Visual in this file was generated with Microsoft Copilot.** (Gjelder den AI-genererte merdillustrasjonen som inngår i forhåndsvisningene.)

## Lisens

Ingen lisens er angitt i denne README-filen. Legg til en egen `LICENSE`-fil dersom prosjektet skal distribueres under en bestemt lisens.
