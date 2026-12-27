# Polar Alert – Android-Projekt

Ein Android-Starterprojekt in Kotlin/Jetpack Compose.

## Enthalten
- Dunkles Polarlicht-Design
- Aktueller planetarer KP-Index aus dem NOAA/SWPC-Feed
- Separat schaltbare Handy-Benachrichtigung und lauter Benachrichtigungskanal
- Einstellbare KP-Alarmschwelle
- Hintergrundprüfung über WorkManager (Android-Mindestintervall: 15 Minuten)

## APK erstellen
1. Android Studio installieren.
2. Dieses ZIP entpacken und den Ordner `PolarAlertAndroid` in Android Studio öffnen.
3. Gradle-Synchronisierung abwarten.
4. Ein Android-Gerät per USB verbinden oder einen Emulator starten.
5. Menü **Build → Build Bundle(s) / APK(s) → Build APK(s)** wählen.

## Wichtige Hinweise
- Dies ist ein funktionsfähiger Projekt-Prototyp, keine bereits signierte/installierbare APK.
- Beim ersten Start die Benachrichtigungsberechtigung erlauben.
- Android kann Hintergrundaufgaben durch Energiesparfunktionen verzögern.
- Der KP-Index ist nur ein grober geomagnetischer Indikator. Diese erste Version berechnet noch keine standortgenaue Sichtbarkeit und prüft keine Bewölkung.
- Die Benachrichtigungen verwenden den Android-Kanal „Polarlicht-Alarm“. Ton/Lautstärke können zusätzlich in den Android-Systemeinstellungen für diesen Kanal geregelt werden.
- NOAA-Datenabruf benötigt eine Internetverbindung.
