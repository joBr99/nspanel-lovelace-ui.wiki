# cardEntities
![image](https://user-images.githubusercontent.com/102996011/190120141-13da0024-261d-4cd9-a104-13416c224004.png)  

4 vertikal angeordnete Steuerelemente (Erstellung der "PageItem" siehe [ioBroker ALIAS Definition](https://github.com/joBr99/nspanel-lovelace-ui/wiki/ioBroker-ALIAS-Definitionen))  

```typescript  
let Seitenname: PageType =
{
    "type": "cardEntities",
    "heading": "Deine Überschrift",
    "useColor": true,
    "subPage": false,
    "parent": undefined,
    "items": [
        { id: "Dein_Erstellter_Alias_1", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_2", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_3", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_4", Weitere Parameter siehe Alias Definition }
    ]
};
```


# cardGrid
![image](https://user-images.githubusercontent.com/102996011/216006497-24b09a3c-28a9-41f0-b822-2b8e56491703.png)   
 
![image](https://user-images.githubusercontent.com/102996011/216006611-32155c9c-84ba-48eb-8b07-2485d80eb99b.png)  

6 horizontal angeordnete Steuerelemente (in 2 Reihen je 3 Steuerelemente) (Erstellung der "PageItem" siehe [ioBroker ALIAS Definition](https://github.com/joBr99/nspanel-lovelace-ui/wiki/ioBroker-ALIAS-Definitionen))  

```typescript  
let Seitenname: PageType =
{
    "type": "cardGrid",
    "heading": "Deine Überschrift",
    "useColor": true,
    "subPage": false,
    "parent": undefined,
    "items": [
        { id: "Dein_Erstellter_Alias_1", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_2", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_3", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_4", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_5", Weitere Parameter siehe Alias Definition },
        { id: "Dein_Erstellter_Alias_6", Weitere Parameter siehe Alias Definition }
    ]
};
```

***
  
