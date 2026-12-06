# Unsere Date-Schüssel

Eine kleine Web-App für zwei: Date-Ideen als farbige Zettel in eine gemeinsame Schüssel werfen und zufällig ziehen.
Läuft komplett kostenlos auf **GitHub Pages** (Seite) und **Firebase Spark** (Datenspeicher).

Die Kategorien sind Fern-Date, Kurzes Date, Tagesausflug und Reise. Ihr schaltet zwischen „Getrennt“ und „Zusammen“ um, und „Überraschung“ zieht dann passend.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die ganze App |
| `firestore.rules` | Sicherheitsregeln für Firestore |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | damit die App auf dem Homescreen wie eine richtige App aussieht |

## Einrichtung (ca. 15 Minuten)

### 1. Firebase-Projekt anlegen
1. Auf <https://console.firebase.google.com> mit deinem Google-Konto anmelden, **Projekt hinzufügen** wählen und einen Namen vergeben (z. B. `date-schuessel`). Google Analytics brauchst du nicht.
2. Das Projekt bleibt im kostenlosen **Spark**-Tarif. Gib keine Zahlungsdaten an.

### 2. Anonyme Anmeldung aktivieren
**Build → Authentication → Jetzt starten → Sign-in method → Anonym → Aktivieren**.
(Ihr müsst euch nirgends einloggen. Jedes Gerät bekommt still im Hintergrund eine anonyme Kennung.)

### 3. Firestore anlegen
1. **Build → Firestore Database → Datenbank erstellen**, Standort z. B. `eur3 (europe-west)`, im **Produktionsmodus** starten.
2. Öffne den Tab **Regeln**, ersetze den Inhalt durch den Inhalt von `firestore.rules` und klicke auf **Veröffentlichen**.

### 4. Web-App registrieren und Konfiguration kopieren
1. **Projektübersicht → Zahnrad → Projekteinstellungen → Allgemein → Meine Apps → Web (`</>`)**, einen Namen eingeben und registrieren. Firebase Hosting musst du **nicht** anhaken.
2. Kopiere das angezeigte `firebaseConfig`-Objekt und ersetze damit in `index.html` den markierten Block oben im `<script>`.
   > Die Werte sind kein Geheimnis. Sie sind dafür gedacht, öffentlich im Browser zu stehen. Geschützt wird alles über die Regeln und euren geheimen Schüssel-Link.

### 5. Auf GitHub Pages veröffentlichen
1. Lege auf GitHub ein neues Repository an, z. B. `date-schuessel`. Es muss **öffentlich (Public)** sein, denn GitHub Pages ist im Gratis-Tarif nur für öffentliche Repos verfügbar. Eure Zettel liegen nicht im Repo, sondern in Firebase.
2. Lade alle Dateien hoch (z. B. per *Add file → Upload files*).
3. Unter **Settings → Pages → Build and deployment** wählst du *Deploy from a branch* mit Branch `main` und Ordner `/ (root)`. Dann speichern.
4. Nach ca. einer Minute ist die App unter `https://DEIN-NAME.github.io/date-schuessel/` erreichbar.

### 6. Domain in Firebase freigeben
**Authentication → Einstellungen → Autorisierte Domains → Domain hinzufügen** und `DEIN-NAME.github.io` eintragen.

## Benutzung
1. Öffne die App, wähle deinen Anzeigenamen und tippe auf **Los geht's**. Dabei wird eure Schüssel mit einem zufälligen geheimen Code erstellt.
2. Unten auf **Partner einladen** tippen und den Link schicken. Wer den Link öffnet, landet in derselben Schüssel.
3. Auf dem iPhone in Safari **Teilen → Zum Home-Bildschirm**, auf Android im Chrome-Menü **Zum Startbildschirm hinzufügen** wählen.

**Wichtig:** Wer den Einladungslink hat, kann eure Schüssel sehen. Schick ihn also nur an deinen Partner.
Der Code ist auf dem Gerät gespeichert. Auf einem neuen Gerät öffnest du einfach wieder den Einladungslink.

## Kosten
Der Spark-Tarif ist kostenlos und braucht keine Zahlungsdaten. Er enthält täglich 50.000 Lesevorgänge und 20.000 Schreibvorgänge in Firestore sowie 1 GiB Speicher. Für zwei Personen reicht das um ein Vielfaches.
Ohne hinterlegte Zahlungsmethode kann auch nichts versehentlich etwas kosten. Im schlimmsten Fall pausiert der Dienst, bis das Kontingent wieder frei ist.
