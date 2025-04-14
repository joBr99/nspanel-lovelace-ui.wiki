
![image](https://github.com/user-attachments/assets/3f1621e0-26c4-4590-9fc8-d5756370e352)


**Inhalt:**
* [Aufbau des Alexa Players](#aufbau-des-alexa-players)   
   * [Player im Live-Betrieb](#player-im-live-betrieb)
   * [Bedienungselemente / Anzeigen](#bedienungselemente--anzeigen)
* [Erstellung der Seitenvariable für die cardMedia](#erstellung-der-seitenvariable-f%C3%BCr-die-cardmedia)
   * [Variablen Beispiele](#variablen-beispiele)
      * [Standard Beispielvorlage für AlwaysOnDisplay](#standard-beispielvorlage-f%C3%BCr-alwaysondisplay)
      * [Standard Beispielvorlage ohne AlwaysOnDisplay](#standard-beispielvorlage-ohne-alwaysondisplay)
* [Der Auto-Alias](#der-auto-alias)

# Aufbau des Alexa Players 
**(vollständig ab NSPanelTs.ts - Version 4.7.1)**

![image](https://github.com/user-attachments/assets/8e83b0f5-b8f5-4a64-83e8-2bdd70707427)


## Player im Live-Betrieb:


![TabTip_gVrfrvydjm](https://github.com/user-attachments/assets/e2be8a75-fc26-4949-8a1e-4486818a4eb3)


# Der Auto-Alias
```
let Alexa: PageType = 
{
    type: 'cardMedia',
    heading: 'Alexa',
    items: [
        {   
            id: AliasPath + 'Media.PlayerAlexa', 
            adapterPlayerInstance: 'alexa2.0.',
            mediaDevice: 'G070RR1075220388', 
            speakerList: ['Überall','Gartenhaus','Esszimmer','Echo Dot Küche','Echo Spot Buero'],
            //analog alexa2.0. Music-Provider
            playList: [
                // 'Amazon-Music.XXX',
                // 'Amazon-Music-Playlist.XXX',
                // 'Audible.XXX',
                // 'Meine-Bibliothek.XXX',
                // 'Meine-Bibliothek-Playlist.XXX',
                // 'Spotify.XXX',
                // 'Spotify-Playlist.XXX',
                // 'TuneIn.XXX',
                // 'TuneIn-Playlist.XXX',
                'Amazon-Music-Playlist.Mein Discovery Mix',
                'Amazon-Music-Playlist.Songs 2025',
                'Amazon-Music-Playlist.Songs 2021',
                'Amazon-Music-Playlist.Songs 2020',
                'TuneIn.Radio Bob National',
                'TuneIn.NDR2',
                'TuneIn.FFN',
                'Spotify-Playlist.Rock Party',
                'Spotify-Playlist.This Is Nightwish',
                'Spotify-Playlist.PartyPlaylist'
            ],
            equalizerList: [
                'Bassboost','Klassik','Dance', 'Deep', 'Electronic', 'Flat', 'Hip-Hop', 'Rock', 
                'Metal', 'Jazz', 'Latin', 'Tonstärke', 'Lounge', 'Piano'
            ],
            playerMediaIcon: 'logo-alexa',
            colorMediaIcon: colorAlexa,
            colorMediaArtist: Yellow,
            colorMediaTitle: Yellow,
            alwaysOnDisplay: true,
            autoCreateALias: true
        }
    ]
};
```