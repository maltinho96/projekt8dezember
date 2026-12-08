# projekt8dezember

Eine kleine Mitmach-Seite im Stil eines Wahl-O-Mats: Man klickt sich durch sechs Aussagen, bekommt eine passende Organisation vorgeschlagen und verschickt mit einem Klick eine freundliche E-Mail.

Die Seite ist eine einzige Datei (`index.html`). Sie braucht keinen Server und keine Installation.

## Online stellen mit GitHub Pages

1. Auf github.com ein neues Repository mit dem Namen `projekt8dezember` anlegen (öffentlich).
2. Die Datei `index.html` (und optional diese README) hochladen. Am einfachsten über „Add file → Upload files“.
3. Im Repository auf **Settings → Pages** gehen.
4. Unter „Build and deployment“ als Quelle **Deploy from a branch** wählen, Branch `main`, Ordner `/ (root)`, speichern.
5. Nach ein bis zwei Minuten ist die Seite erreichbar unter `https://<dein-github-name>.github.io/projekt8dezember/`.

Alternativ mit Git (im Ordner mit der Datei):

```
git init
git add index.html README.md
git commit -m "Erste Version von projekt8dezember"
git branch -M main
git remote add origin https://github.com/<dein-github-name>/projekt8dezember.git
git push -u origin main
```

## Vor dem Veröffentlichen prüfen

- **E-Mail-Adressen:** In `index.html` stehen im Abschnitt `ORGS` Adressen wie `info@finanzwende.de`. Bitte jede einzelne auf der offiziellen Webseite der Organisation nachprüfen und bei Bedarf ändern. Eine falsche Adresse würde Mails ins Leere schicken.
- **Texte:** Die Aussagen (`THESEN`) und die Gewichtung sind bewusst einfach gehalten. Du kannst sie anpassen, zum Beispiel um Umwelt- oder Mietthemen zu ergänzen.
- **Kosten:** Die Seite nennt die Fördermitgliedschaft nur allgemein („ein paar Euro im Monat“). Genaue Mindestbeiträge bitte auf den Webseiten der Organisationen prüfen und gegebenenfalls ergänzen.
- **Datenschutz:** Die Seite speichert nichts und sendet nichts an einen Server. Die E-Mail entsteht im Mailprogramm der Person. Für eine Impressumsangabe brauchst du trotzdem einen Namen und eine Kontaktadresse, wenn du die Seite öffentlich betreibst.

## Wie es funktioniert

1. Startseite mit kurzer Erklärung und Hinweis zu Kosten.
2. Sechs Aussagen mit „Stimme zu“, „Teils, teils“ oder „Stimme nicht zu“.
3. Die Antworten werden pro Organisation gewichtet. Die beste Übereinstimmung gewinnt, die zweitbeste wird als Alternative gezeigt.
4. Optionale Felder für Vorname und Stadt, dann öffnet sich ein vorbereiteter E-Mail-Entwurf (`mailto:`-Link). Die Person kann den Text vor dem Absenden ändern.
