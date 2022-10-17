# **Übersicht**

---

## **Einleitung**

Dokumentation der Socket Trigger

An Socket emits darf sich bei Bedarf eingeklinkt werden um die übermittelten Daten mitzulesen und hierüber eigene lokale Spielerweiterungen zu betreiben

---

## **Schnittstellen**

**General Events**

- [**markenUpdate**](markenUpdate.md)

  Löst aus, wenn sich der Marken Stand des Nutzers ändert

- [**muenzenUpdate**](muenzenUpdate.md)

  Löst aus, wenn sich der Münzen Stand des Nutzers ändert

---

**Building Events**

- [**buildingAssigned**](buildingAssigned.md)

  Löst aus, wenn ein Gebäude einer Leitstelle untergeordnet wird

- [**buildingDelete**](buildingDelete.md)

  Löst aus, wenn ein Gebäude gelöscht wird

- [**departmentBuy**](departmentBuy.md)

  Löst aus, wenn der Nutzer ein neues Gebäude erworben hat

- [**departmentMove**](departmentMove.md)

  Löst aus, wenn der Nutzer ein Gebäude verschiebt

- [**departmentRename**](departmentRename.md)

  Löst aus, wenn der Nutzer ein Gebäude umbennent

---

**Mission Events**

- [**newCall**](newCall.md)

  Löst aus, wenn der Nutzer einen neuen Anruf erhält

- [**newMission**](newMission.md)

  Löst aus, wenn der Nutzer einen neuen Einsatz eröffnet

- [**missionStatus**](missionStatus.md)

  Löst aus, wenn der Einsatz eines Nutzers seinen Status verändert

- [**finishMission**](finishMission.md)

  Löst aus, wenn der Einsatz eines Nutzers beendet wird

- [**patientStatus**](patientStatus.md)

  Löst aus, wenn ein Patient den Status ändert

---

**Vehicle Events**

- [**vehicleBuy**](vehicleBuy.md)

  Löst aus, wenn der Nutzer ein neues Fahrzeug kauft

- [**vehicleDelete**](vehicleDelete.md)

  Löst aus, wenn der Nutzer ein neues Fahrzeug löscht/verkauft

- [**vehicleFMS**](vehicleFMS.md)

  Löst aus, wenn sich der Status eines Fahrzeuges ändert

- [**vehicleMove**](vehicleMove.md)

  Löst aus, wenn der Nutzer ein Fahrzeug auf eine andere Wache verlegt

- [**vehiclePath**](vehiclePath.md)

  Löst aus, wenn das Fahrzeug eines Nutzers eine neue Route erhält

- [**vehicleRename**](vehicleRename.md)

  Löst aus, wenn der Benutzer ein Fahrzeug umbennent

---

**Course Events**

- [**courseStatus**](courseStatus.md)

  Wird ausgeführt, wenn ein Lehrgang den Status wechselt

- [**newCourse**](newCourse.md)

  Wird ausgeführt, wenn ein Lehrgang erstellt wird

---

**Association Events**

- [**associationCustomMissionLog**](associationCustomMissionLog.md)

  Wird ausgeführt, wenn eine Nachricht von einem Spieler in den Einsatzlog eines freigebenen Einsatzes gesendet wird.

- [**associationMessage**](associationMessage.md)

  Wird ausgeführt, wenn eine Nachricht im Verband gesendet wird
