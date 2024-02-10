
![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/511c6f48-ca56-4f19-a5c2-b7997247bdb3)

!!! Diese Seite befindet sich aktuell im Aufbau !!!

**Inhalt:**
* [Aufbau des Spotify-Premium Players](#aufbau-des-spotify-premium-players)   
   * [Voraussetzungen für den Spotify Premium Player](#voraussetzungen-f%C3%BCr-den-spotify-premium-player)
   * [Bekannte Fehler des Spotify-Premium Adapters umgehen](#bekannte-fehler-des-spotify-premium-adapters-umgehen)
   * [Player im Live-Betrieb](#player-im-live-betrieb)
   * [Bedienungselemente / Anzeigen](#bedienungselemente--anzeigen)
* [Erstellung der Seitenvariable für die cardMedia](#erstellung-der-seitenvariable-f%C3%BCr-die-cardmedia)
   * [Variablen Beispiele](#variablen-beispiele)
      * [Standard Beispielvorlage für AlwaysOnDisplay](#standard-beispielvorlage-f%C3%BCr-alwaysondisplay)
      * [Standard Beispielvorlage ohne AlwaysOnDisplay](#standard-beispielvorlage-ohne-alwaysondisplay)
* [Erstellung der Spotify-Premium Listen](#erstellung-der-spotify-premium-listen)
   * [Speaker Liste (Array speakerList)](#speaker-liste-array-speakerlist)
   * [Favoriten Liste](#favoriten-liste)
   * [Individuelle Wiedergabe Liste (Array playList)](#individuelle-wiedergabe-liste-array-playlist)
* [Der Auto-Alias](#der-auto-alias)
* [cardMedia Spotify-Premium FAQ](#cardmedia-sonos-faq)

# Aufbau des Spotify-Premium Players 
**(vollständig ab NSPanelTs.ts - Version 4.3.3.42)**

![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/0d725e34-6ef1-4e0e-8b70-ad1548e8f6b2)

## Voraussetzungen für den Spotify-Premium Player:
Der Player benötigt eine korrekt eingerichtete Instanz des ioBroker Spotify-Premium Community Adapters:
https://github.com/iobroker-community-adapters/ioBroker.spotify-premium

## Bekannte Fehler des Spotify-Premium Adapters umgehen:
Damit die Elapsed/Duration Anzeige nicht permanent auf 0:00 zurückspringt, ist es die Instanz-Empfehlungen zu ignorieren und folgende Einstellungen zu verwenden:
![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/e7566c9e-1637-46f6-9aac-6262b67addcf)

Weiter Infos zu diesem Fehler:
https://github.com/iobroker-community-adapters/ioBroker.spotify-premium/issues/167

## Player im Live-Betrieb:

![Nextion_Editor_Flp8X3uvVi](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/fe01d80f-8540-4447-a1e4-a184eef8be10)

## Bedienungselemente / Anzeigen
### 1. Seitentitel  

Der dem Parameter "heading" aus der Seitenvariable der cardMedia (z.B. Spotify-Premium) wird visualisiert, wenn keine Wiedergabe erfolgt. 

Wenn folgender Inhalt:   
* Playlist: This Is
* Playlist:
* Album:
* Track:
* Artist:
enthalten ist, wird dieser Content-Typ bereinigt visualisiert

### 2. Navigation zur nächsten Seite  
* siehe [Navigation](ioBroker-Navigation)  

### 3. Track (Elapsed|Duration)  
* Titel  
* Verstrichene Zeit (Minuten/Sekunden) des aktuell abgespielten Titels   
* Gesamtlänge (Minuten/Sekunden) des aktuell abgespielten Titels 

> Die Aktualisierung in Sekunden steht in Abhängigkeit zur Spotify-Premium Adapterinstanz und steht per Default auf 10 Sekunden.  
Das führt zu unschönen Ergebnissen in Verbindung mit einem bekannten Fehler des Adapters. Die Zeit sollte demnach auf 1 Sekunde reduziert werden.

### 4. Interpret | Album  
Folgende Datenpunkte der Spotfiy-Premium Adapterinstanz werden berücksichtigt:  
* Interpret 
* Album  

### 5. Player An/Aus (Stop)   
* Stopp (Icon blau)

### 6. Volume lauter
* Die Feinjustierung der aktuellen Lautstärke in Einerschritten (+1) 

### 7. Volume zwischen 0% und 100%
* Die Feinjustierung der aktuellen Lautstärke erfolgt stufenlos zwischen 0% und 100%
> [!NOTE]  

### 8. Repeat-Funktion      
* Es sind keine weiteren Einstellungen zu berücksichtigen. 

### 9. Equalizer
> [!NOTE]  
> Dieses Steuerelement wird nicht über die Spotify-Premium Instanz gesteuert

#### Steuerelement als Equalizer:
![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/66ef5685-e7de-43e5-a574-84e15779799f)

> [!IMPORTANT]
> Die Spotify-Premium Adapterinstanz verfügt nicht über Klangsteuerungs-Datenpunkte. Es kann jedoch bei SONOS die HTTP API https://github.com/jishi/node-sonos-http-api#usage genutzt werden oder alternativ bei z.B. Alexa die 3-Punkt Klangsteuerung.  
>
> Für den Fall, dass der Equalizer aktiv genutzt werden soll, bitte weiteren Link befolgen: https://github.com/joBr99/nspanel-lovelace-ui/wiki/ioBroker---FAQ-&-Anleitungen#12-equalizer-f%C3%BCr-cardmedia

### 10. Track Liste
* Sofern eine Playlist abgespielt wird die eine Trackliste enthält, so wird diese automatisch geladen.

> Sollten weitere Tracks vorhanden sein, so können diese über den rechtsangeordneten Pfeil erreicht werden  

### 11. Spotify-Premium Playlist
* Das Array playList im PageItem wird genutzt. 

Wenn das Array leer ist [], dann werden die Playlisten automatisch aus dem Adapter geladen.

Andernfalls können die bevorzugten Playlists dort manuell eingetragen werden  

### 12. Spotify-Premium Speaker Liste
2 Varianten
* Ist das Array leer [], dann werden die Wiedergabegeräte automatisch importiert
* Das Array speakerList im PageItem wird genutzt. Die Wiedergabegeräte sind dort manuell einzutragen

### 13. Nächster Track
* Sofern ein weiterer Titel in der Track Liste verfügbar ist, so wird dieser ausgewählt

### 14. Play / Pause   
* Umschaltung zwischen Play und Pause

### 15. Volume leiser
* Die Feinjustierung der aktuellen Lautstärke in Einerschritten (-1)  

### 16. Shuffle
* Umschaltung zwischen Shule an/aus, soffern das Wiedergabemedium dieses unterstützt

### 17. Vorheriger Track
* Sofern ein weiterer Track vor dem aktuell abgespielten Titel in der Track Liste verfügbar ist, so wird dieser ausgewählt 

### 18. Player Logo / Seek Funktion
Per Standard ist der Seek-Modus aktiv. Dieser wird mit Klick auf das Logo des Players aufgerufen:  
![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/a290987f-6b2e-40c1-9524-3837bbe79407)  

Jetzt ist es möglich eine Position des Tracks (Titels) in 10% Schritten zu erreichen (vor- und zurückspulen).  
![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/09e2ce7b-15bb-4b31-afe7-8d749f824828)
 
### 19. Navigation zur vorherigen Seite  
* siehe [Navigation](ioBroker-Navigation)  

# Erstellung der Seitenvariable für die cardMedia

![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/c3e5ffba-70a5-4630-8fe4-1cf09952bdeb)

> [!CAUTION]
> Nicht zu empfehlen!!!: Der Parameter autoCreateALias kann ebenfalls entfernt werden, jedoch muss ein korrekter Media-Alias mit dem Channel "media" und den vom NSPanelTs.ts - Skript erwarteten Datenpunkten dann "per Hand" erstellt werden. Da es nahezu unmöglich ist unter ioBroker einen korrekten und vollständigen Media-Alias zu erstellen, übernimmt das Skript mit diesem Parameter diese Aufgabe.  

