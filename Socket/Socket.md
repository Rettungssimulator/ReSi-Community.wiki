# **Übersicht**

---

## **Einleitung**

Dokumentation der Socket Trigger

An Socket emits darf sich bei Bedarf eingeklinkt werden um die übermittelten Daten mitzulesen und hierüber eigene lokale Spielerweiterungen zu betreiben

---

## **Schnittstellen**

**General Events**

- [**markenUpdate**](markenUpdate)

  Löst aus, wenn sich der Marken Stand des Nutzers ändert

- [**muenzenUpdate**](muenzenUpdate)

  Löst aus, wenn sich der Münzen Stand des Nutzers ändert

---

**Building Events**

- [**buildingAssigned**](buildingAssigned)

  Löst aus, wenn ein Gebäude einer Leitstelle untergeordnet wird

- [**buildingDelete**](buildingDelete)

  Löst aus, wenn ein Gebäude gelöscht wird

- [**departmentBuy**](departmentBuy)

  Löst aus, wenn der Nutzer ein neues Gebäude erworben hat

- [**departmentMove**](departmentMove)

  Löst aus, wenn der Nutzer ein Gebäude verschiebt

- [**departmentRename**](departmentRename)

  Löst aus, wenn der Nutzer ein Gebäude umbennent

---

**Mission Events**

- [**newCall**](newCall)

  Löst aus, wenn der Nutzer einen neuen Anruf erhält

- [**newMission**](newMission)

  Löst aus, wenn der Nutzer einen neuen Einsatz eröffnet

- [**missionStatus**](missionStatus)

  Löst aus, wenn der Einsatz eines Nutzers seinen Status verändert

- [**finishMission**](finishMission)

  Löst aus, wenn der Einsatz eines Nutzers beendet wird

- [**patientStatus**](patientStatus)

  Löst aus, wenn ein Patient den Status ändert

---

**Vehicle Events**

- [**vehicleBuy**](vehicleBuy)

  Löst aus, wenn der Nutzer ein neues Fahrzeug kauft

- [**vehicleDelete**](vehicleDelete)

  Löst aus, wenn der Nutzer ein neues Fahrzeug löscht/verkauft

- [**vehicleFMS**](vehicleFMS)

  Löst aus, wenn sich der Status eines Fahrzeuges ändert

- [**vehicleMove**](vehicleMove)

  Löst aus, wenn der Nutzer ein Fahrzeug auf eine andere Wache verlegt

- [**vehiclePath**](vehiclePath)

  Löst aus, wenn das Fahrzeug eines Nutzers eine neue Route erhält

- [**vehicleRename**](vehicleRename)

  Löst aus, wenn der Benutzer ein Fahrzeug umbennent

---

**Course Events**

- [**courseStatus**](courseStatus)

  Wird ausgeführt, wenn ein Lehrgang den Status wechselt

- [**newCourse**](newCourse)

  Wird ausgeführt, wenn ein Lehrgang erstellt wird

---

**Association Events**

- [**associationCustomMissionLog**](associationCustomMissionLog)

  Wird ausgeführt, wenn eine Nachricht von einem Spieler in den Einsatzlog eines freigebenen Einsatzes gesendet wird.

- [**associationMessage**](associationMessage)

  Wird ausgeführt, wenn eine Nachricht im Verband gesendet wird
