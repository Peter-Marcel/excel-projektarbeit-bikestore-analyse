# Bike Store – Verkaufsanalyse 2021–2026

**Excel-Abschlussprojekt im Rahmen meiner Weiterbildung zum Datenanalysten bei DataSmart Point**  
Marcel Peter · November 2026

*Wie hat sich unser Bike Store entwickelt und wo können wir unser Budget gezielter einsetzen?*

## Ausgangslage und Leitfragen
Für die Planung des kommenden Marketing- und Einkaufsbudgets habe ich die Verkaufs- und Produktdaten des BikeStores von 2021 bis 2026 ausgewertet. Ziel war es, herauszufinden, welche Regionen besonders viel zum Gewinn beitragen, welche Produkte dort gut laufen und in welchen Regionen der Gewinnbeitrag gering ist. Aus diesem Vergleich wollte ich ableiten, welche unserer erfolgreichsten Produkte wir in schwächeren Regionen gezielt bewerben könnten, um dort den Absatz zu steigern.

Ich habe dazu folgende Leitfragen aufgestellt:
1. Wie haben sich Umsatz und Gewinn unseres Bike Stores von 2021 bis 2026 entwickelt?
2. In welchen Ländern und Regionen erzielen wir den höchsten Gewinn, in welchen den niedrigsten?
3. Welche Produkte laufen besonders gut und wo können wir sie gezielt bewerben?
4. Welche Zielgruppen sollten wir mit der Werbung ansprechen?
5. Welche Artikel tragen wenig zum Gewinn bei?.

## Datenaufbereitung und Kennzahlen

Bevor ich mit den Auswertungen gestartet bin, habe ich die Rohdaten (BikeSales und BikeProducts) systematisch geprüft und bereinigt:
* **Datenbereinigung:** Unvollständige und fehlerhafte Zeilen entfernt sowie Datentypen (Datum, Zahlenformate) sauber vereinheitlicht.
* **Preis- & Rechnungsprüfung:** Stückpreise (Unit_Price) aus den Verkaufsdaten mit dem Produktstamm (BikeProducts) abgeglichen und fehlerhafte Rechnungsbeträge neu berechnet.
* **Kennzahlen & Auswertung:** Einkaufskosten, Profit und Gewinnmargen je Verkauf ermittelt und über strukturierte Pivot-Tabellen nach Jahren, Quartalen, Regionen, Zielgruppen und Kategorien ausgewertet.
* **Visualisierung:** Aufbau von zwei interaktiven Excel-Dashboards (*Unternehmensentwicklung weltweit* und *Regionen- und Sortimentsanalyse*) inklusive Datenschnitten (Slicern).

## 3. Zentrale Ergebnisse & Kennzahlen

| Kennzahl / Bereich | Ergebnis aus der Analyse | Was leiten wir daraus ab? |
| :--- | :--- | :--- |
| **Stärkste Region** | Kalifornien erzielte von 2021 bis 2026 mit **38,06 Mio. €** den höchsten Gewinnbeitrag. | Wir schauen uns an, welche Produkte in Kalifornien besonders gut laufen. Daraus ergeben sich erste Ideen für die Werbung in schwächeren Regionen. |
| **Erfolgreichstes Fahrrad in Kalifornien** | Das **Mountain-200 Black, Größe 38**, brachte 2023 in Kalifornien unter den Fahrrädern den höchsten Gewinnbeitrag. | Mit diesem Modell würden wir unseren ersten Werbetest starten. |
| **Mögliche Testregion** | North Carolina erzielte von 2021 bis 2026 einen Gewinnbeitrag von **548 €**. | Hier würden wir das Mountain-200 Black gezielt bewerben und prüfen, ob wir dadurch mehr Fahrräder dieses Modells verkaufen. |
| **Standort mit Prüfbedarf** | In Alabama lag der Gewinnbeitrag **2026 bei nur 26 €**. | Zuerst prüfen wir, ob der Standort geöffnet war und ob wir alle Verkäufe erfasst haben. Erst danach lässt sich beurteilen, ob sich Werbung lohnt oder ob wir eine Schließung in Betracht ziehen sollten. |

## 4. Handlungsempfehlungen für Marketing & Einkauf
* **Gezielte Testwerbung:** Bestseller aus den Top-3-Regionen (z. B. *Mountain-200 Black, 38*) gezielt in schwächeren Regionen wie North Carolina testen und die Kampagnen auf die Hauptzielgruppe (31–40 Jahre) ausrichten.
* **Sortimentsbereinigung:** Je Produktkategorie die schwächsten Artikel (z. B. *Road-650 Red, 52* oder *Mountain-500 Black, 52*) auf Absatz und Gewinnbeitrag prüfen und gegebenenfalls aus dem Einkauf nehmen.
* **Standortbewertung:** Schwache Standorte wie Alabama (nur 26 € Gewinnbeitrag in 2026) gezielt prüfen – entweder durch lokale Maßnahmen ankurbeln oder den Standort schließen.
