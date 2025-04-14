
![image](https://github.com/user-attachments/assets/ae2f690a-220e-4004-a387-0828708d4fc5)

Der Alexa-Player baut auf den Alexa2-Adapter auf und benötigt eine alexa.X. Instanz.  

Durch die Struktur der bereitgestellten Datenpunkte des Adapters ist er wie folgt eingeschränkt:  
- Keine Bereitstellung von Bibliotheken oder Playlists, d.h. es kann ausschließlich vorab definierter Content abgespielt werden. Ein dynamisches Laden von Playlists kann somit gegenwärtig nicht realisiert werden.   
- Keine Bereitstellung von Tracklists, d.h. Inhalte von Alben oder Playlists können nicht realisiert werden  
- Keine Funktionen wie z.B. Seek oder Crossfade, etc.  

Alleinstellungsmerkmal: 
- Der Alexa-Player kann auf die Equalizer-Funktionen des Device (bass, midrange, treble) zugreifen.   
- Der Player kann die Musik von einem Bereich zum anderen (Einzelne Devices oder Device-Gruppen) übertragen (schieben)  

**Inhalt:**
* [Aufbau des Alexa Players](#aufbau-des-alexa-players)   
   * [Player im Live-Betrieb](#player-im-live-betrieb)
   * [Bedienungselemente / Anzeigen](#bedienungselemente--anzeigen)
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