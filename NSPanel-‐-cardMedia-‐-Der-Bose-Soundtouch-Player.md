**Inhalt:**
* [Aufbau des Bose Soundtouch Players](#aufbau-des-sonos-players)   
   * [Player im Live-Betrieb](#player-im-live-betrieb)
   * [Bedienungselemente / Anzeigen](#bedienungselemente--anzeigen)
* [Erstellung der Seitenvariable für die cardMedia](#erstellung-der-seitenvariable-f%C3%BCr-die-cardmedia)
   * [Variablen Beispiele](#variablen-beispiele)
      * [Standard Beispielvorlage für AlwaysOnDisplay](#standard-beispielvorlage-f%C3%BCr-alwaysondisplay)
      * [Standard Beispielvorlage ohne AlwaysOnDisplay](#standard-beispielvorlage-ohne-alwaysondisplay)
* [Der Auto-Alias](#der-auto-alias)

# Aufbau des BOSE Soundtouch Players 
**(vollständig ab NSPanelTs.ts - Version 4.3.3.35)**

![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/8eb277a7-e90b-48b4-90fa-6da516bdeb5d)  

![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/93ae8ff5-3ffa-40b4-b5ba-fb51c4aa5873)  



![image](https://github.com/joBr99/nspanel-lovelace-ui/assets/102996011/40d49ed5-b6a7-49aa-b5bb-b019295e25df)

> [!CAUTION]
>```TypeScript
>let BoseSoundtouch: PageType =
>{
>    'type': 'cardMedia',
>    'heading': 'Bose Soundtouch',
>    'items': [{ 
>                id: AliasPath + 'Media.PlayerBoseSoundtouch', 
>                adapterPlayerInstance: "bosesoundtouch.0.",
>                speakerList: ['Wohnzimmer'],
>                playList: [],
>                colorMediaIcon: White,
>                colorMediaArtist: Yellow,
>                colorMediaTitle: Yellow,
>                alwaysOnDisplay: true,
>                autoCreateALias: true
>             }]
>};
>```