Das PageItem enthält keinen equalizerString --> Die Favoriten werden automatisch aus dem Datenpunkt: `sonos.0.root.<DEVICE_IP>.favorites_list_array` extrahiert:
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
>                colorMediaIcon: White,
>                colorMediaArtist: Yellow,
>                colorMediaTitle: Yellow,
>                alwaysOnDisplay: true,
>                autoCreateALias: true
>             }]
>};
>```