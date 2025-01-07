### **Optionale / spezifische Angaben**:  
  
#### Angaben für icon-Farbe:  
* `offColor` :  Farbe für ausgeschaltet
* `onColor` :  Farbe für eingeschaltet
* `useColor` :  wird mit  `true` oder `false` angegeben und verwendet bei `true` die definierten Config-Parameter **defaultOnColor** und **defaultOffColor**, sofern keine `onColor` oder `offColor` im `<PageItem>` als Parameter definiert sind  
* `colorScale` :  Colorscale ist ein Farbverlauf von Rot über Gelb nach Grün mit einem Bereich von 0 bis 10.
  * `val_min` -> Rot
  * `val_max` -> Grün
  * in Verbindung mit `val_best`, ist `val_best` Grün und `val_min` und `val_max` Rot  
  
> [!IMPORTANT]  
> Sofern keine icon-Farbe definiert wird, gibt es eine Default Farbkombination. Kann unter **defaultColor** (**defaultOnColor** & **defaultOffColor**) in der Konfiguration festgelegt werden.  
  
#### Angaben für Label:
* `prefixName` : Erweiterung für `name`. Setzt einen Text als Prefix vor  `name`
* `suffixName` : Erweiterung für `name`. Setzt einen Text als Postfix nach  `name` 
* `buttonText` : ersetzt den Standard Text “PRESS” auf der cardEntities 
* `fontSize` : Auf der **cardGrid(2)** kann man mit diesem Attribut die Schriftgröße auf  einen Wert zw. **0** und **5** gesetzt werden. Wird begleitet vom Attribut `useValue` mit dem Wert `true`:    
  * **Font 0** - Default - Size 24 (No Icons, Support for various special chars from different langs)
  * **Font 1** - Size 32 (Icons and limited chars)  
  * **Font 2** - Size 32 (No Icons, Support for various special chars from different langs)  
  * **Font 3** - Size 48 (Icons and limited chars)  
  * **Font 4** - Size 80 (Icons and limited chars)  
  * **Font 5** - Size 128 (ascii only)  
  
#### Definition Icons:
* `icon` : Ein Icon für den An-Status
* `icon2` : Ein Icon für den Aus-Status. `icon2` wird nicht bei allen Alias unterstützt
 
> [!NOTE]  
> Die Icon-Namen müssen aus der [Icondatei](https://htmlpreview.github.io/?https://github.com/jobr99/Generate-HASP-Fonts/blob/master/cheatsheet.html) stammen. `icon` bzw. `icon2` übersteuern ein Icon welches per Default vom Alias kommt. Bei vielen Alias ist es nicht notwendig ein `icon(2)` zu definieren. Die Option steht einem aber jederzeit zur Verfügung.  
  
#### Einheiten - Werte - Diverses:
* `unit` :  in Hochkomma gesetzte Einheit (z.B. °C) gilt nicht für alle Alias Rollen
* `useValue` :  muss auf `true`, wenn `fontSize` genutzt wird
* `minValue` :  legt den Startwert für den Slider fest
* `maxValue` :  legt den Endwert für den Slider fest
* `modeList` :  Ermöglicht ein **InSelPopup** für die Auswahl weiterer Werte. Wird in `[``, ``, ``]` gefasst und enthält eine kommaseparierte Liste an Werten 
* `inSel_ChoiceState` : definiert, ob ein ausgewählter Wert auf einem **InSelPopup** einen Fokus erhält. Wird mit `true` oder `false`angegeben
* `monobutton` : wenn als Schalter ein echter Hardware-Taster verbaut ist, wird immer _true/false_ für einen Umschaltvorgang gesendet. In dem Fall wird ein Taster emuliert und es ist `true` zu setzen. Andernfalls wird ein Schalter emuliert nud es ist `false` zu setzen. 
  
#### Angaben für Licht:  
* `interpolateColor` :  wird mit  `true` oder `false` angegeben und errechnet bei `true` die aktuelle Farbe des Leuchtmittels  
* `colormode` :  wird bei ALIAS RBG verwendet, um XY-Farbwerte zu errechnen und zu benutzen. Wert ist per default “rgb” und bei Verwendung von XY Farbübersetzungen: “xy”
  
  #### Angaben für PopupLight  
  * `minValueBrightness` :  legt den Startwert für den Slider Helligkeit fest
  * `maxValueBrightness` :  legt den Endwert für den Slider Helligkeit fest
  * `minValueColorTemp` :  legt den Startwert für den Slider Farbtemperatur fest
  * `maxValueColorTemp` :  legt den Endwert für den Slider Farbtemperatur fest
  
#### Angabe für Rolladen (PopupShutter)
* `secondRow` : gehört zur popupPage Shutter (Text für die zweite Zeile)  
* `minValueLevel` : definiert die kleinste Position (Down)
* `maxValueLevel` : definiert die größte Position (Up)
* `minValueTilt` :  definiert die - kleinste Lamellenposition-Stellung
* `maxValueTilt` :  definiert die - größte Lamellenposition-Stellung  
  