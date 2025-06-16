# Home

## Introductie
Day Ahead Optimizer (DAO) is een softwareoplossing die helpt bij het optimaliseren van energieverbruik en -opslag op basis van dynamische energieprijzen. DAO verzamelt gegevens van energiemarkten zoals Entsoe en NordPool, evenals weersvoorspellingen, en gebruikt geavanceerde algoritmen om de inzet van batterijen, warmtepompboilers en elektrische voertuigen te optimaliseren.

## Belangrijkste functies
- **Dynamische energieprijsanalyse**: DAO haalt actuele energieprijzen op en gebruikt deze voor optimalisatie.
- **Weersvoorspellingen**: Gebruikt meteorologische gegevens om zonne-energieproductie te voorspellen.
- **Optimalisatie van energieverbruik**: Berekening van de beste momenten om energie op te slaan of te verbruiken.
- **Ondersteuning voor verschillende hardware**: Compatibel met HA-installaties op arm64, amd64 en i386-processors.

## Hoe werkt DAO?
DAO gebruikt **Mixed-Integer Linear Programming (MILP)** om een optimale strategie te berekenen voor energieverbruik en opslag. Dit algoritme houdt rekening met:
- Zonne-energieproductie op basis van weersvoorspellingen.
- Kosten en opbrengsten van energieverbruik en teruglevering.
- Laad- en ontlaadstrategieën voor batterijen en elektrische voertuigen.
- Verwarmingsmomenten voor warmtepompboilers.

## Repository en documentatie
- **[GitHub Repository](https://github.com/corneel27/day-ahead)** – Bevat de volledige codebase en actieve discussies.
- **[Installatiehandleiding](https://github.com/corneel27/day-ahead/blob/main/dao/DOCS.md)** – Gedetailleerde instructies voor installatie en configuratie.
- **[Tweakers Forum](https://gathering.tweakers.net/forum/list_messages/2293338)** – Community-discussies en inzichten over DAO.
