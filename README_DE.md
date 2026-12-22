# ChatGPT Chrome Installationshilfe

**Sprachen:** [English](README.md) | [Русский](README_RU.md) | [Deutsch](README_DE.md) | [Español](README_ES.md) | [Français](README_FR.md) | [简体中文](README_ZH.md)

Eine einfache Windows-Hilfe, die bei der Installation der offiziellen ChatGPT-Erweiterung in Google Chrome helfen kann, wenn der übliche Installationsvorgang nicht funktioniert.

## Funktionsweise

Die Hilfe verwendet einen Eintrag in der Windows-Registrierungsdatenbank, um die offizielle ChatGPT-Chrome-Erweiterung über den Mechanismus zur externen Installation von Chrome-Erweiterungen zu registrieren.

Die enthaltene `.reg`-Datei fügt unter folgendem Schlüssel den Zeichenfolgenwert `update_url` mit dem Wert `https://clients2.google.com/service/update2/crx` hinzu:

`HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`

Sie enthält keine modifizierte oder neu verpackte Erweiterung.

## Voraussetzungen

- Windows
- Google Chrome
- Internetverbindung

## Getestet unter

- Betriebssystem: Windows 11
- Browser: Google Chrome
- Ergebnis: Vom Projektautor erfolgreich installiert und getestet.

## Installation

1. [Laden Sie das neueste ZIP-Archiv herunter](https://github.com/umt1917/chatgpt-chrome-install-helper/releases/latest/download/ChatGPT_Chrome_install_helper.zip).
2. Entpacken Sie das Archiv.
3. Überprüfen Sie die `.reg`-Datei, bevor Sie sie ausführen.
4. Führen Sie die Registrierungsdatei aus und bestätigen Sie die Windows-Abfrage.
5. Starten Sie Google Chrome bei Bedarf neu.
6. Prüfen Sie, ob die offizielle ChatGPT-Erweiterung in Chrome erschienen ist.

Das Installationsverhalten kann je nach Chrome- und Windows-Richtlinien variieren.

## Sicherheit

- Die Registrierungsdatei fügt unter folgendem Schlüssel den Zeichenfolgenwert `update_url` (`https://clients2.google.com/service/update2/crx`) hinzu:
  `HKEY_CURRENT_USER\Software\Google\Chrome\Extensions\hehggadaopoacecdllhhajmbjkdcmajg`
- Überprüfen Sie die `.reg`-Datei immer, bevor Sie sie ausführen.
- Die Erweiterung wird über den Google-Mechanismus zur Aktualisierung von Erweiterungen bezogen.
- Führen Sie niemals modifizierte Dateien aus nicht vertrauenswürdigen Quellen aus.
- Weitere Hinweise zum sicheren Umgang finden Sie unter [SECURITY.md](SECURITY.md).

## Haftungsausschluss

Dies ist ein inoffizielles Community-Projekt. Es steht in keiner Verbindung zu OpenAI oder Google und wird von diesen weder unterstützt noch empfohlen.

Die Nutzung erfolgt auf eigenes Risiko. Der Autor ist nicht verantwortlich für Probleme, die durch Änderungen an der Windows-Registrierungsdatenbank verursacht werden.

## Lizenz

MIT-Lizenz. Siehe [LICENSE](LICENSE).
