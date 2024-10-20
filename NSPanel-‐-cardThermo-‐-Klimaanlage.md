Die Dokumentation erfolgt auf Basis von Test-Datenpunkten unter 0_userdata.0. , da kein physisches Testgerät via Adapter zur Verfügung stand.

## cardThermo als "Klimaanlage" im Live-Betrieb

![Nextion_Editor_y0GuTvMgd0](https://github.com/user-attachments/assets/32cb3891-1d9b-43a6-b88f-37194149a4bc)

## Test-Datenpunkte unter 0_userdata.0...

Diese Dokumentation der Klimaanlage bezieht sich auf den vollen Funktionsumfang der cardThermo im Zusammenspiel mit einem Alias-Channel vom Typ Klimaanlage. In der Realität sind wahrscheinlich nicht alle Datenpunkte erforderlich, da das physische Klima-Gerät ggfs. nicht alle Funktionalitäten bereitstellt. Im Alias werden somit die Original-Datenpunkte des jeweiligen Klima-Adapters zugeordnet.

![image](https://github.com/user-attachments/assets/f42cdc70-5d5d-4d4a-b7f3-2065fd52cd61)

## Alias vom Channel Typ "Klimaanlage"
![image](https://github.com/user-attachments/assets/0fea258e-de90-456b-a9c9-1e0c87f738ef)

* ACTUAL ist die aktuelle IST-Raumtemperatur und kann auf den internen Temperatur-Sensor-Datenpunkt des NSPanels, oder auf einen externen Temperatur-Sensor Datenpunkt zeigen.  
  ![image](https://github.com/user-attachments/assets/d127f8a0-2142-470b-a00f-715ccd895845)  

* SET ist die SOLL-Temperatur  
  ![image](https://github.com/user-attachments/assets/2a5c6b45-fe54-4c19-be6e-9f3e3c532a62)  

* ACTUAL2 (Definition weiter unten beschrieben) ist ein optionaler 2. Setpoint  
  ![image](https://github.com/user-attachments/assets/04c8b379-44cd-423a-b632-ea0ce87507b8)  
  Wenn ACTUAL2 in der Variable definiert wurde, dann wird der 2. Setpoint ebenfalls in der cardThermo angezeigt

Die "numerischen" Datenpunkte für das Popup können über das "+" Symbol im Gerätemanager erzeugt werden:  
![image](https://github.com/user-attachments/assets/e47d9e35-ddae-47cf-bf62-5c3592e66780)
Beim Klick auf einen Wert wird der Wert des Array,s 0, 1, 2, 3, 4, etc. an den Datenpunkt übergeben

Außerdem kann bei Bedarf eine weitere Setpoint-Temperatur definiert werden. Hierzu ist dann ebenfalls ein optionaler Datenpunkt mit dem "+" Symbol anzulegen. Dieser muss als **ACTUAL2** benannt werden.

## Funktionalität der Icon-Leiste  

![image](https://github.com/user-attachments/assets/4c1216d0-e31a-45e4-a640-61d33989a5c7)

Im Gerätemanager wird im Alias der Datenpunkt "MODE" über das Stift-Symbol definiert. 

![image](https://github.com/user-attachments/assets/ca924b1b-5882-4b31-8d71-a0845dd0de3a)

Sollte der Adapter des Klimagerätes über einen "Mode"-Datenpunkt verfügen, so kann dieser hier mit den verfügbaren Funktionen synchronisiert werden.

![image](https://github.com/user-attachments/assets/77eccb8c-4499-4e40-9d12-0b2db6f70cf2)

Auch wenn der Adapter keinen Mode-Datenpunkt bereitstellt, so kann ein manuell angelegter Datenpunkt unter 0_userdata.0... genutzt werden und mit einem separaten Blockly/Javascript entsprechende Datenpunkte des Adapters steuern.

> [!IMPORTANT]  
> Es sind nur die Bezeichner **OFF**, **AUTO**, **COOL**, **HEAT**, **ECO**, **FAN_ONLY** und **DRY** erlaubt!
>
> Icons können entsprechend verschoben und nicht vorhandene Funktionen entfernt werden. Eine Umbenennung von z.B. **COOL** in **COLD **wird keine Funktionaltät für das Icon haben.

### Beispiel: 

![image](https://github.com/user-attachments/assets/e7f6e28b-e947-498d-989f-8d21046f8e56)  

wäre somit:  
![image](https://github.com/user-attachments/assets/21392765-54f9-40b9-b8da-e6bf62ce0817)  

Der Datenpunkt erhält den numerischen Wert der Aufzählung, Daher ist der korrekte Name wie **COLD** nicht relevant. Das Script benötigt jedoch den Namen **COOL** zur Darstellung des Icons. 


## Die cardThermo Definition im NSPanel-Script

**Minimale Definition**
```typescript
let Test_Klimaanlage: PageType =
{
    'type': 'cardThermo',
    'heading': 'Test Klimaanlage',
    'items': [{   
                id: 'alias.0.NSPanel_1.TestKlimaanlage', 
                minValue: 50, 
                maxValue: 250,
                stepValue: 5,
             }]
};
```

**Maximale Definition**
```typescript
let Test_Klimaanlage: PageType =
{
    'type': 'cardThermo',
    'heading': 'Test Klimaanlage',
    'items': [{   
                id: 'alias.0.NSPanel_1.TestKlimaanlage', 
                minValue: 50, 
                maxValue: 250,
                stepValue: 5,
                iconArray: ['power-standby','air-conditioner','snowflake','fire','alpha-e-circle-outline','fan','water-percent','swap-vertical-bold'],
                popupThermoMode1: ['Auto','0','1','2','3'],
                popupThermoMode2: ['Auto','0','1','2','3','4','5'],
                popupThermoMode3: ['Auto','Manual','Boost',],
                popUpThermoName: ['Schwenk-Modus', 'Speed', 'Temperatur'],
                icon: 'fan',
                setThermoAlias: ['popupKlima_Mode_1','popupKlima_Mode_2','popupKlima_Mode_3'],
                //setThermoDestTemp2: 'ACTUAL2'
             }]
};
```

type: muss 'cardThermo' sein
heading: frei definierbare Überschrift
items

Standard-Items:   
* id: der im Gerätemenager erstellt Alias vom Channel-Typ "Klimaanlage"
* minValue: die minimal zu schaltende Soll-Temperatur der Klimatisierung (multipliziert mit 10 --> 5°C = 50)
* maxValue: die maximal zu schaltende Soll-Temperatur der Klimatisierung (multipliziert mit 10 --> 25°C = 250)
* stepValue: die Schrittfolge in der die Soll-Temperatur gesteuert wird (multipliziert mit 10 --> 0,5°C = 5)
* iconArray: (optional) in diesem Array können abweichende Icons definiert werden
  ![image](https://github.com/user-attachments/assets/761cc8a4-f6cc-441f-9f40-7677e7017062)

Popup:  
![image](https://github.com/user-attachments/assets/361bd3c0-e539-44ca-9bca-4eb4649d7c65)

* popupThermoMode1: (optional) falls verwendet, werden unter der Solltemperatur 3 Punkte visualisiert über die ein Popup aufgeschaltet wird. Innerhalb dieses Arrays werden die möglichen Zustände definiert. 
* popupThermoMode2: (optional) falls verwendet, werden unter der Solltemperatur 3 Punkte visualisiert über die ein Popup aufgeschaltet wird. Innerhalb dieses Arrays werden die möglichen Zustände definiert. 
* popupThermoMode3: (optional) falls verwendet, werden unter der Solltemperatur 3 Punkte visualisiert über die ein Popup aufgeschaltet wird. Innerhalb dieses Arrays werden die möglichen Zustände definiert. 
* popUpThermoName: Überschriften der 3 möglichen Zeilen im Popup der cardThermo
* icon: Das icon, welches im Popup erscheint
* setThermoAlias: Die "numerischen" Datenpunkte, welche im Alias optional definiert wurden 

Optionaler Setpoint
* setThermoDestTemp2: (optional) falls definiert, werden 2 Soll-Temperaturen visualisiert

## Separates Script zum Steuern spezieller Datenpunkte

Beispiel Blockly:  
![image](https://github.com/user-attachments/assets/765c3c5f-e5e3-467c-844d-1da3dcb94bf3)  

Beispiel JS:

```typescript
// Z.B. für die Mode's aus der Iconleiste
on({ id: [].concat(['0_userdata.0.Test.Klimaanlage.Mode']), change: 'ne' }, async (obj) => {
  switch ((obj.state ? obj.state.val : '')) {
  	case 0:
            // mache etwas wenn das 1. Icon gedrückt wurde
            // setze z.B. DatenpunktXY auf true oder schreibe eine abweichende Zahl in einen Datenpunkt...
  		break;
  	case 1:
            // mache etwas wenn das 2. Icon gedrückt wurde
  		break;
  	case 2:
            // mache etwas wenn das 3. Icon gedrückt wurde
            // schreibe z.B. "cold" in einen Datenpunkt
  		break;
  	case 3:
            // usw.
  		break;
  }
});
```

oder in Kombination mit dem Popup:

Blockly:  

![image](https://github.com/user-attachments/assets/9d599e43-6f5e-4ef9-84bf-e3413945bd4d)

JS:  
```typescript
// Z.B. für die Mode's aus der Iconleiste
on({ id: [].concat(['0_userdata.0.Test.Klimaanlage.Mode']), change: 'ne' }, async (obj) => {
  switch ((obj.state ? obj.state.val : '')) {
  	case 0:
    // mache etwas wenn das 1. Icon gedrückt wurde
  		break;
  	case 1:
    // mache etwas wenn das 2. Icon gedrückt wurde
  		break;
  	case 2:
    // mache etwas wenn das 3. Icon gedrückt wurde
  		break;
  	case 3:
    // usw.
  		break;
  }
});

// Auswerten des ersten Popup Wertes in der obersten
// Popup-Zeile
on({ id: [].concat(['0_userdata.0.Test.Klimaanlage.popupKlima_Mode_1']), change: 'ne' }, async (obj) => {
  switch ((obj.state ? obj.state.val : '')) {
  	case 0:
    // mache etwas wenn der 1. Wert gewählt wurde
  		break;
  	case 1:
    // mache etwas wenn der 2. Wert gewählt wurde
  		break;
  	case 2:
    // mache etwas wenn der 3. Wert gewählt wurde
  		break;
  	case 3:
    // usw.
  		break;
  }
});
```