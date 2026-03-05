# Introductie
Day Ahead Optimizer (DAO) is een softwareoplossing die helpt bij het optimaliseren van energieverbruik en -opslag op basis van dynamische energieprijzen. DAO verzamelt gegevens van energiemarkten zoals Entsoe, Tibber en NordPool, evenals weersvoorspellingen, en gebruikt geavanceerde algoritmen om de inzet van batterijen, warmtepompen, (warmtepomp)boilers en elektrische voertuigen te optimaliseren.

# Belangrijkste functies
- **Dynamische energieprijsanalyse**: DAO haalt actuele energieprijzen op en gebruikt deze voor optimalisatie.
- **Weersvoorspellingen**: Gebruikt meteorologische gegevens om zonne-energieproductie en de warmtebehoefte voor verwarming te voorspellen.
- **Optimalisatie van energieverbruik**: Berekening van de beste momenten om energie op te slaan of te verbruiken.
- **Ondersteuning voor verschillende hardware**: Compatibel met HA-installaties op arm64, amd64-processors.

# Hoe werkt DAO?
DAO gebruikt **Mixed-Integer Linear Programming (MILP)** om een optimale strategie te berekenen voor energieverbruik en opslag. Dit algoritme houdt rekening met:
- Zonne-energieproductie op basis van weersvoorspellingen.
- Kosten en opbrengsten van energieverbruik en teruglevering.
- Laad- en ontlaadstrategieën voor batterijen en elektrische voertuigen.
- Verwarmingsmomenten voor warmtepompen en (warmtepomp)boilers.

# Repository en documentatie
- **[GitHub Repository](https://github.com/corneel27/day-ahead)** – Bevat de volledige codebase en actieve discussies.
- **[Installatiehandleiding](https://github.com/corneel27/day-ahead/blob/main/dao/DOCS.md)** – Gedetailleerde instructies voor installatie en configuratie die nog niet in deze WIKI zijn verwerkt.
- **[Tweakers Forum](https://gathering.tweakers.net/forum/list_messages/2293338)** – Community-discussies en inzichten over DAO.
