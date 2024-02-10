![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/c92b3f4f-9f7a-40a8-b08b-f267ceed71a6)

!!! Diese Seite befindet sich aktuell im Aufbau !!!

**Inhalt:**
* [Aufbau des Spotify-Premium Players](#aufbau-des-spotify-premium-players)   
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
Damit die Elapsed/Duration Anzeige nicht permanent auf 0:00 zurückspringt, ist es die Instanz-Empfehlungen zu ignorieren und olgende Einstellungen zu verwenden:
![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/e7566c9e-1637-46f6-9aac-6262b67addcf)

Weiter Infos zu diesem Fehler:
https://github.com/iobroker-community-adapters/ioBroker.spotify-premium/issues/167


