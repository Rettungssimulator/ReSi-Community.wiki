# 1. Einsätze
## Grundgerüst
```json
{
    "id":0,
    "name":"",
    "fireValue":x,
    "credits":x,
    "icon":"",
    "neededVehicles":{
        
    },
    "maxCalls":x,
    "patients":{
        "min":x,
        "max":x
    }
    "variants":[
        {
            "id":0,
            "calls":[
                x
            ],
        },
        {
            "id":1,
            "calls":[
                x
                ],
            "neededVehicles":{
                
            },
            "radioMessageProbability": x,
            "radioMessageVariants": [
                {
                    "id": 0,
                    "radioMessages": [
                        [x,y,z],
                        [x,y]
                     ]
               }
            ],
            "fireValue":x,
            "credits":x
        }
    ]
}
```
## Beispiel
```json
{
    "id":0,
    "name":"Mülleimerbrand",
    "fireValue":95,
    "credits":900,
    "icon":"fire",
    "neededVehicles":{
        "lf":1
    },
    "maxCalls":1,
    "variants":[
        {
            "id":0,
            "calls":[
                "0",
                "1",
                "223",
                "239",
                "240",
                "241"
            ],
        },
        {
            "id":1,
            "calls":[
                "70",
                "71"
                ],
            "neededVehicles":{
                "lf":3,
                "dlk": 1
            },
            "radioMessageProbability": 90,
            "radioMessageVariants": [
                {
                    "id": 0,
                    "radioMessages": [
                        [0,0],
                        [5,60,70]
                     ]
               }
            ],
            "fireValue":185,
            "credits":1500
        }
    ]
}
```
Jeder Einsatz benötigt folgende Parameter auf oberster Ebene:
* `id` int - Fortlaufende Nummer
* `name` string - Einsatzstichwort
* `fireValue` int - Einsatzdauer [Bei reinen RD Einsätzen -> 1]
* `credits` int - Vergütung
* `icon` string - Name des Icons
* `neededVehicles` array - Benötigte Fahrzeuge
* `maxCalls` int - Maximale Anzahl an Anrufern für diesen Einsatz
* `variants` array - Einsatzvarianten

Optional:
* `patients` array [`min` int, `max` int] Anzahl der Verletzten

Jeder Einsatz benötigt Variante 0. Dies ist die Standardvariante.  Jede weitere Variante bekommt eine fortlaufende Zahl als `id`.
Jede Variante benötigt `calls`.
Folgende Parameter können in Varianten definiert werden, und überschreiben dann die Werte aus der obersten Ebene:
* `fireValue` int - Einsatzdauer [Bei reinen RD Einsätzen -> 1]
* `credits` int - Vergütung
* `neededVehicles` array - Benötigte Fahrzeuge
* `maxCalls` int - Maximale Anzahl an Anrufern für diesen Einsatz
* `patients` array [`min` int, `max` int] Anzahl der Verletzten

Folgende Parameter sind optional und regeln Funksprüche und Lagemeldungen in Einsatzvarianten:
* `radioMessageProbability` int - Wahrscheinlichkeit für Funksprüche [1-100] - Notwendig wenn Funksprüche verfügbar sind
* `radioMessageVariants` array - Funkspruchvarianten

Parameter in einer Funkspruchvariante `radioMessageVariants`:
* `id` int - Fortlaufende Nummer
* `radioMessages` array - Funksprüche dieser Funkspruchvariante

Parameter in `radioMessages`:
Jeweils ein Array mit den Indexen `[x,y,z]`:
* `x` int - notwendig - FunkspruchID aus `radioMessages.json`
* `y` int - notwendig - Benötigter Einsatzfortschritt zum generieren dieser Lagemeldung [0-99] - Die Funksprüche in `radioMessages` müssen nach diesem Wert absteigend sortiert sein.
* `z` int - optional - Wahrscheinlichkeit für das Auftreten dieser Lagemeldung [1-99] - Weglassen = 100

## Vergütung und Dauer
`fireValue` und `credits` werden von uns mit einem Generator automatisch ausgerechnet. Dafür benötigen wir lediglich die geplante Einsatzdauer in Minuten, wenn alle benötigten Fahrzeuge vor Ort sind.

# 2. Anrufe
## Grundgerüst
### JSON Struktur
```json    
{
    "id": X,
    "dialog": "",
    "name": "",
    "place": "",
    "object": "",
    "injured": ""
}
```
### Beispiel
```json
{
    "id": 70,
    "dialog": "Hallo, §lastName§ am Apparat. Hier hat sich eben ein Verkehrsunfall ereignet und es tritt Kraftstoff aus dem Auto aus.",
    "name": "Ich bin §fullName§.",
    "place": "Ich bin §address§. Ich stelle mich an die Fahrbahn und winke Ihnen.",
    "object": "Im Wagen vor mir fuhr ein junges Mädchen und plötzlich ist sie einem Tier ausgewichen. Nun liegt ihr §objectStart§Auto im Graben§objectEnd§ und verliert Kraftstoff. Ich habe die Dame aus dem Auto geholt, ihr geht es erstaunlicherweise gut. Im Gegensatz zu ihrem Auto.",
    "injured": "Wie gesagt: Ich habe die Frau aus dem Auto geholt. Sie ist nicht verletzt."
}
```
## Parameter
* `§objectStart§` `§objectEnd§` - Umschließen das Ereignis: `Hier liegt ein §objectStart§Auto im Graben§objectEnd§`
* `§name§` - Vorname: `Max`
* `§lastName§` - Nachname: `Mustermann`
* `§fullName§` - Vor- & Nachname: `Max Mustermann`
* `§salutation§` - Anrede: `Herr`
* `§lastNameSalut§` - Anrede mit Nachname: `Herr Mustermann`
* `§address§` - Vollständige Adresse: `in der Musterstraße 3 in Musterstadt`
* `§city§` - Stadt: `Musterstadt`
* `§road§` - Straße mit Präfix & Hausnummer: `in der Musterstraße 3`
* `§roadOnly§` - Straße mit Hausnummer: `Musterstraße 3`
* `§roadOnlyNoNumber§` - Straße ohne Hausnummer: `Musterstraße`
* `§housenumber§` - Hausnummer: `3`
* `§injuries§` - Anzahl Verletzte: `0`
