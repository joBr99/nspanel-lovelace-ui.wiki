# popUpNotify  

Status: in Erstellung:
 
Das ganze LUI Thema ist am Wachsen. Nun gibt es von der popUpNotify Page schon zwei verschiedene Varianten.
Diese wollen wir hier beschreiben:

## popUpNotify - alte Variante

**Beschreibung**:  
Die alte Variante kennt man am ehesten von Info-Popus zur Tasmota oder TFT Version.  
  
![image](https://user-images.githubusercontent.com/102996011/189373507-41a10711-afc0-4186-b94b-690bc1805a7f.png)
  
**Datenpunkte**:  
* popupNotifyHeading
* popupNotifyText
* popupNotifyInternalName
* popupNotifyButton1Text
* popupNotifyButton2Text
* popupNotifySleepTimeout
* popupNotifyAction
  
**Zuordnung Datenpunkte**:  
  
![popupnotify_v1](https://user-images.githubusercontent.com/99131208/200187862-a31a3223-0a1b-4d53-82e8-a93467dd19ce.jpg)
  
**Nutzung**:  
Vor der Version **v3.5.0** per Default nutzbar. Ab der Version **v3.5.0** bleibt die alte Version erstmal per Default nutzbar. Stellt man den Datenpunkt **popupNotifyLayout** auf 2 erhält man das neue popUpNotify, zur Nutzung des alten muss man dann den Wert 1 hinterlegen.  
  
**Beispiel**:  
  
Bei der [Anleitung der AlarmCard](https://github.com/joBr99/nspanel-lovelace-ui/wiki/ioBroker---FAQ-&-Anleitungen#2-alarm-page) gibt es zwei verschiedene Beispiele für die Nutzung der popUpNotify Page.  
  
  
## popUpNotify - Layout 2
  
**Beschreibung**:  
Ab Version **v3.5.0** verfügbar.  
Layout 2 bringt neue Funktionen mit sich wie Schriftgröße, Schriftfarbe, ein Icon mit definierbarer Farbe, etc.

![image](https://user-images.githubusercontent.com/99131208/200184667-88d4104c-5e6c-453b-8eb5-3f27183ef85a.png)  
    
**Neue Datenpunkte**:  
Die neuen Datenpunkte werden automatisch beim Starten des Skriptes angelegt. Zur Übersicht hier die neuen Datenpunkte aufgelistet:  
  
* popupNotifyHeadingColor
* popupNotifyTextColor
* popupNotifyButton1TextColor
* popupNotifyButton2TextColor
* popupNotifyLayout
* popupNotifyFontIdText (Schriftgröße)
* popupNotifyIcon
* popupNotifyIconColor
  
**Zuordnung Datenpunkte**:   
  
![popupnotify_v2](https://user-images.githubusercontent.com/99131208/200187887-1fbffa97-9d77-4681-bb58-384e2209c365.jpg)
  
  
**Nutzung**:  
Ab der Version **v3.5.0** bleibt die alte Version erstmal per Default nutzbar.  Stellt man den Datenpunkt **popupNotifyLayout** auf 2 erhält man das neue popUpNotify, zur Nutzung des alten muss man dann den Wert 1 hinterlegen.  
  
**Emulator (Layout 2)**:    
[Zum Blockly](https://github.com/joBr99/nspanel-lovelace-ui/blob/main/ioBroker/Blockly/PopupNotify_layout2_Emulator.xml)
