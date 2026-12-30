# Einkaufsliste aufs iPhone bringen

Die App ist eine Web-App. Du legst sie einmal kostenlos ins Internet und holst sie dann aus Safari auf den Home-Bildschirm. Danach startet sie wie eine normale App über ihr eigenes Icon, im Vollbild und ohne Adressleiste. Du brauchst keinen App Store und kein Apple-Entwicklerkonto.

**Deine Daten bleiben auf dem iPhone.** Ins Internet kommen nur die Programmdateien, keine Einkaufsliste.

---

## Was in diesem Ordner liegt

| Datei | Wozu |
|---|---|
| `index.html` | die ganze App |
| `manifest.webmanifest` | Name, Farben und Icon für den Home-Bildschirm |
| `sw.js` | sorgt dafür, dass die App auch ohne Internet startet |
| `icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png` | das App-Icon |
| `ANLEITUNG.md` | diese Anleitung |

---

## Einmalig: App ins Internet legen (GitHub Pages, kostenlos)

Das geht am einfachsten am Computer.

1. **GitHub-Konto anlegen** auf [github.com](https://github.com), falls du noch keins hast.
2. **Neues Repository anlegen:** oben rechts **＋ → New repository**.
   - Name z. B. `einkauf`
   - **Public** auswählen (GitHub Pages ist für kostenlose Konten nur bei öffentlichen Repositories verfügbar)
   - **Create repository**
3. **Dateien hochladen:** auf der neuen Seite **uploading an existing file** anklicken. Alle Dateien *aus* diesem Ordner hineinziehen, also nicht den Ordner selbst. `index.html` muss ganz oben liegen. Dann **Commit changes**.
4. **Seite einschalten:** **Settings → Pages**. Bei **Source** „Deploy from a branch“ wählen, darunter Branch **main** und Ordner **/ (root)**, dann **Save**.
5. Nach ein bis zwei Minuten steht oben auf der Pages-Seite deine Adresse, z. B.
   `https://dein-name.github.io/einkauf/`

---

## Einmalig: App auf den Home-Bildschirm holen

1. Öffne die Adresse auf dem iPhone in **Safari**.
2. Tippe auf **Teilen** (Quadrat mit Pfeil nach oben), je nach iOS-Version unten oder hinter **⋯**.
3. Wähle **Zum Home-Bildschirm**. Falls dort der Schalter **Als Web-App öffnen** erscheint, lass ihn eingeschaltet.
4. Lass den Namen „Einkauf“ stehen oder ändere ihn, dann **Hinzufügen**.

Ab jetzt startest du die App über das gelbe Listen-Icon.

> **Wichtig:** Die App vom Home-Bildschirm und dieselbe Seite in Safari speichern getrennt. Trag deine Liste deshalb nur in der App vom Home-Bildschirm ein.

---

## Update auf eine neue Version

1. Vorher in der App sichern: **⋮ → Alles als Datei sichern**, und die Datei z. B. in „Dateien“ ablegen.
2. Im GitHub-Repository **Add file → Upload files** und die neue `index.html` und `sw.js` hochladen. Sie ersetzen die alten. Dann **Commit changes**.
3. Etwa zehn Minuten warten, so lange hält GitHub die alte Version noch vor. Dann die App auf dem iPhone mit Internetverbindung öffnen. Zeigt sie noch die alte Version, schließ sie ganz (vom unteren Rand hochwischen und die App wegschieben) und öffne sie erneut.

Deine Einträge bleiben bei einem Update erhalten. Die Sicherung ist nur zur Vorsicht.

---

## Daten sichern und auf ein anderes Gerät übertragen

- **Sichern:** ⋮ → **Alles als Datei sichern**, dann z. B. „In Dateien sichern“ oder per AirDrop verschicken.
- **Laden:** ⋮ → **Sicherung importieren** und die Datei auswählen. Gleich danach kannst du das noch mit **Rückgängig** zurücknehmen.

Die Sicherung enthält Liste, Kategorien, Unterlisten, Sortierung, Status und die Preise aus den Kassenbons. Den API-Key enthält sie nicht.

---

## Kassenbons einlesen

**⋮ → Kassenbon einlesen**, dann einen Weg wählen:

- **Mit KI:** API-Key auf [console.anthropic.com](https://console.anthropic.com) anlegen (kostenpflichtig, am besten mit Ausgabenlimit) und einmal in der App eintragen. Das Foto geht an Anthropic. Den Key niemals in eine Datei im GitHub-Repository schreiben.
- **Auf dem Gerät (Tesseract):** kostenlos, das Foto bleibt auf dem iPhone. Beim ersten Mal ist Internet nötig. Ungenauer als die KI.

Danach prüfst du Laden, Datum und alle Positionen und tippst **Speichern**. Die Preisdatei sicherst du unter **⋮ → Bons und Preise**.

**Preisverlauf:** beim Bearbeiten eines Produkts oder unter **⋮ → Bons und Preise**. Die dicke Linie ist der Normalpreis, orange Punkte sind Angebote.

**Kostenschätzung:** die Zeile „≈ … €“ über der Liste antippen. Dort steht, wie sich die Summe zusammensetzt.

---

## Schätzpreise

**⋮ → Mitgelieferte Schätzpreise laden.** Danach gilt für jeden Artikel ohne eigenen Preis eine Schätzung (mit ~ markiert). Ändern kannst du sie unter „Element bearbeiten“. Neue Schätzungen lädst du als Datei über **Schätzpreise aus Datei laden**; sie ersetzen die alten je Artikel. Deine bezahlten Preise bleiben getrennt. **Export für KI oder andere App** speichert alle Elemente mit Menge, Einheit und Schätzpreisen samt Anleitung für die KI; die angepasste Datei lädst du genauso wieder.

---

## Wenn etwas nicht klappt

| Problem | Lösung |
|---|---|
| Die App öffnet sich mit Adressleiste in Safari | Icon löschen und neu über **Teilen → Zum Home-Bildschirm** anlegen. Dabei **Als Web-App öffnen** einschalten. |
| „Zum Home-Bildschirm“ fehlt | Die Seite in **Safari** öffnen, nicht in Chrome oder der Vorschau einer anderen App. Im Teilen-Menü ganz nach unten scrollen. |
| Die Seite zeigt „404“ | Ein paar Minuten warten. Prüfen, ob `index.html` direkt im Repository liegt und nicht in einem Unterordner. |
| Altes Icon oder alte Version | Etwas warten, dann die App ganz schließen und mit Internet neu öffnen. Hilft das nicht: sichern, Icon löschen und neu hinzufügen, Sicherung importieren. |
| Liste ist plötzlich leer | Hast du in Safari statt in der App eingetragen? Das sind getrennte Speicher. Sonst die letzte Sicherung importieren. |

**Hinweis:** iOS kann Daten von Web-Seiten löschen, die man lange nicht benutzt. Für Apps auf dem Home-Bildschirm gilt das normalerweise nicht. Eine Sicherung ab und zu schadet trotzdem nicht.
