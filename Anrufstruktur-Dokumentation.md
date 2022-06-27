# 1. Anrufe

## Grundgerüst

### JSON Struktur

```cs
{
    "id": int,
    "dialog": string,
    "name": string,
    "place": string,
    "object": string,
    "injured": string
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

- `§objectStart§` `§objectEnd§` - Umschließen das Ereignis: `Hier liegt ein §objectStart§Auto im Graben§objectEnd§`
- `§name§` - Vorname: `Max`
- `§lastName§` - Nachname: `Mustermann`
- `§fullName§` - Vor- & Nachname: `Max Mustermann`
- `§salutation§` - Anrede: `Herr`
- `§lastNameSalut§` - Anrede mit Nachname: `Herr Mustermann`
- `§address§` - Vollständige Adresse: `in der Musterstraße 3 in Musterstadt`
- `§city§` - Stadt: `Musterstadt`
- `§road§` - Straße mit Präfix & Hausnummer: `in der Musterstraße 3`
- `§roadOnly§` - Straße mit Hausnummer: `Musterstraße 3`
- `§roadOnlyNoNumber§` - Straße ohne Hausnummer: `Musterstraße`
- `§housenumber§` - Hausnummer: `3`
- `§poi§` - POI Name, ggf. mit Präfix: `im Bahnhof Hamburg-Altona`
- `§injuries§` - Anzahl Verletzte: `0`
