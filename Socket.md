**Übersicht**
================
***
**Einleitung**
---
Dokumentation der Socket Trigger

An Socket emits darf sich bei bedarf eingeklinkt werden um die übermittelten Daten mitzulesen und hierüber eigene lokale Spielerweiterungen zu betreiben

***
**Schnittstellen**
---

**General Events**

* [**markenUpdate**](Socket%20markenUpdate)

    Löst aus, wenn sich der Marken Stand des Nutzers ändert

* [**muenzenUpdate**](Socket%20muenzenUpdate)

    Löst aus, wenn sich der Münzen Stand des Nutzers ändert

___

**Department Events**

* [**departmentBuy**](Socket%20departmentBuy)

    Löst aus, wenn der Nutzer ein neues Gebäude erworben hat

* [**departmentMove**](Socke%20departmentMove)

    Löst aus, wenn der Nutzer ein Gebäude verschiebt
    
* [**departmentRename**](Socke%20departmentRename)

    Löst aus, wenn der Nutzer ein Gebäude umbennent
___

**Mission Events**

* [**newCall**](Socket%20newCall)

    Löst aus, wenn der Nutzer einen neuen Anruf erhält

* [**newMission**](Socket%20newMission)

    Löst aus, wenn der Nutzer einen neuen Einsatz eröffnet
    
* [**missionStatus**](Socket%20missionStatus)

    Löst aus, wenn der Einsatz eines Nutzers seinen Status verändert
    
* [**finishMission**](Socket%20finishMission)

    Löst aus, wenn der Einsatz eines Nutzers beendet wird
    
___

**Vehicle Events**

* [**vehicleBuy**](Socket%20vehicleBuy)

    Löst aus, wenn der Nutzer ein neues Fahrzeug kauft
    
* [**vehicleMove**](Socket%20vehicleMove)

    Löst aus, wenn der Nutzer ein Fahrzeug auf eine andere Wache verlegt
    
* [**vehiclePath**](Socket%20vehiclePath)

    Löst aus, wenn das Fahrzeug eines Nutzers eine neue Route erhält
    
* [**vehicleRename**](Socket%20vehicleRename)

    Löst aus, wenn der Benutzer ein Fahrzeug umbennent
    
* [**vehicleStatus**](Socket%20vehicleStatus)

    Löst aus, wenn sich der Status eines Fahrzeuges ändert