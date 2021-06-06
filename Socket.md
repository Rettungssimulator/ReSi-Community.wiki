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

* [**associationMessage**](Socket%20associationMessage)

  Wird ausgeführt, wenn eine Nachricht im Verband gesendet wird

* [**markenUpdate**](Socket%20markenUpdate)

    Löst aus, wenn sich der Marken Stand des Nutzers ändert

* [**muenzenUpdate**](Socket%20muenzenUpdate)

    Löst aus, wenn sich der Münzen Stand des Nutzers ändert

___

**Building Events**

* [**buildingAssigned**](Socket%20buildingAssigned)

    Löst aus, wenn ein Gebäude einer Leitstelle untergeordnet wird
  
* [**buildingDelete**](Socket%20buildingDelete)

    Löst aus, wenn ein Gebäude gelöscht wird
  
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
  
* [**patientStatus**](Socket%20patientStatus)

    Löst aus, wenn ein Patient den Status ändert
    
___

**Vehicle Events**

* [**vehicleBuy**](Socket%20vehicleBuy)

    Löst aus, wenn der Nutzer ein neues Fahrzeug kauft
  
* [**vehicleDelete**](Socket%20vehicleDelete)

    Löst aus, wenn der Nutzer ein neues Fahrzeug löscht/verkauft
    
* [**vehicleMove**](Socket%20vehicleMove)

    Löst aus, wenn der Nutzer ein Fahrzeug auf eine andere Wache verlegt
    
* [**vehiclePath**](Socket%20vehiclePath)

    Löst aus, wenn das Fahrzeug eines Nutzers eine neue Route erhält
    
* [**vehicleRename**](Socket%20vehicleRename)

    Löst aus, wenn der Benutzer ein Fahrzeug umbennent
    
* [**vehicleFMS**](Socket%20vehicleFMS)

    Löst aus, wenn sich der Status eines Fahrzeuges ändert

___

**Course Events**

* [**courseStatus**](Socket%20courseStatus)

  Wird ausgeführt, wenn ein Lehrgang den Status wechselt
  
* [**newCourse**](Socket%20newCourse)

  Wird ausgeführt, wenn ein Lehrgang erstellt wird