# Deutsch-Lernhelfer

**Demo:** https://himanisuthar-ai.github.io/deutsch-lernhelfer/

Ich lerne selbst Deutsch (aktuell B1). Für Bewerbungen und den Arbeitsalltag in der IT brauche ich vor allem Fachwortschatz. Deshalb habe ich diesen Lernhelfer gebaut.

*I am learning German myself (B1). This helper trains the IT and office vocabulary I need for job applications and work.*

## Funktionen
- **Artikel-Quiz:** der, die oder das? Mit Farben (blau/rot/grün), Plural und Beispielsatz
- **Karteikarten nach dem Leitner-System:** gewusste Karten wandern in ein höheres Fach und kommen seltener dran
- **Aussprache:** Vorlesen mit der Web Speech API des Browsers (deutsche Stimme)
- **Fortschritt** wird im `localStorage` des Browsers gespeichert
- **KI-Modus (optional):** einen eigenen Satz schreiben, Claude korrigiert ihn auf B1-Niveau und erklärt die Fehler

## Technik
HTML · CSS · JavaScript · Web Speech API · localStorage · Claude API

## Wie die Kartenauswahl funktioniert
Jede Karte liegt in Fach 1 bis 5. Eine Karte in Fach 1 bekommt Gewicht 5, in Fach 5 Gewicht 1. So kommen schwierige Wörter öfter dran.

## Ideen für später
- Eigene Wörter hinzufügen
- Mehr Themen (Behörden, Arzt, Wohnung)
