# Hoofdstuk 8: Webshopproject - afronding en beoordeling

## Leerdoelen

In dit hoofdstuk rond je je project af en werk je gericht toe naar de eindbeoordeling.

Je leert:

- systematisch testen;
- je code verbeteren op basis van testresultaten;
- bewijsmateriaal verzamelen voor elk beoordelingscriterium;
- reflecteren op je eigen ontwikkeling.

Aan het einde van dit hoofdstuk lever je een werkend en onderbouwd eindproduct op.

---

## 1. Eindtest

Test minimaal:

1. product toevoegen;
2. product aanpassen;
3. product verwijderen;
4. overzicht laden zonder fout;
5. formulier met foutieve invoer;
6. voorraad aanpassen en opnieuw laden;
7. account aanmaken;
8. account verwijderen;
9. autorisatiecontrole (admin/niet-admin);
10. feedbackmelding bij succesvolle actie.

Gebruik steeds: verwachting versus uitkomst.

### Testtabel (verplicht)

| Actie | Verwachte uitkomst | Werkelijke uitkomst | Verbetering nodig? |
| ----- | ------------------ | ------------------- | ------------------ |
|       |                    |                     |                    |

---

## 2. Verbetering

Werk gericht bij op:

- foutmeldingen;
- validatie;
- leesbaarheid van code;
- navigatie en gebruiksvriendelijkheid;
- autorisatie.

Werk in deze volgorde:

1. fouten die functionaliteit blokkeren;
2. fouten in dataverwerking;
3. feedback en gebruiksvriendelijkheid;
4. codekwaliteit en vormgeving.

---

## 3. Beoordelingsrubric

Per criterium krijg je 0, 1, 3 of 5 punten.

- **5 punten:** uitstekend
- **3 punten:** voldoende
- **1 punt:** beperkt
- **0 punten:** niet aanwezig / werkt niet

| Criterium                       | 5 punten (uitstekend)                              | 3 punten (voldoende)                               | 1 punt (beperkt)                         |
| ------------------------------- | -------------------------------------------------- | -------------------------------------------------- | ---------------------------------------- |
| Werking van de webshop          | Alle kernfuncties werken stabiel                   | Meeste functies werken, enkele fouten              | Nauwelijks werkende functionaliteit      |
| Artikelen tonen (READ)          | Artikelen worden correct en overzichtelijk getoond | Gegevens worden getoond met kleine onvolkomenheden | Slechts deels zichtbaar of onduidelijk   |
| Voorraadbeheer                  | Voorraad klopt en wordt consequent bijgewerkt      | Voorraad werkt, maar niet overal consequent        | Geen werkend voorraadbeheer              |
| Opslaan artikel (CREATE)        | `INSERT` werkt met correcte validatie              | `INSERT` werkt, validatie beperkt                  | Opslaan werkt niet of onbetrouwbaar      |
| Nieuwe klant/account            | Account aanmaken werkt correct en veilig           | Account aanmaken werkt deels                       | Geen bruikbare accountaanmaak            |
| Wijzigen artikel (UPDATE)       | `UPDATE` werkt correct en volledig                 | `UPDATE` werkt gedeeltelijk                        | Wijzigen werkt niet betrouwbaar          |
| Verwijderen artikel (DELETE)    | `DELETE` werkt correct en gecontroleerd            | `DELETE` werkt, met tekortkomingen                 | Verwijderen werkt niet bruikbaar         |
| Feedback aan gebruiker          | Duidelijke succes- en foutmeldingen                | Beperkte feedback aanwezig                         | Geen bruikbare feedback                  |
| Logische layout                 | Structuur is logisch en prettig te volgen          | Structuur is bruikbaar maar onrustig               | Chaotische of onduidelijke opbouw        |
| Duidelijkheid knoppen/navigatie | Knoppen en routes zijn direct duidelijk            | Navigatie is meestal duidelijk                     | Navigatie werkt verwarrend               |
| Autorisatie                     | Autorisatie is correct toegepast waar nodig        | Autorisatie is deels aanwezig                      | Geen bruikbare autorisatie               |
| Vormgeving                      | Verzorgde, consistente vormgeving                  | Basisvormgeving aanwezig                           | Nauwelijks vormgeving                    |
| PHP-codekwaliteit               | Code is logisch, leesbaar en netjes opgebouwd      | Code werkt maar kan duidelijker                    | Code is onoverzichtelijk of foutgevoelig |

> Let op: een functie die niet aantoonbaar getest is, kan niet als “uitstekend” beoordeeld worden.

---

## 4. Wat moet je inleveren per criterium?

Zorg dat je per rubric-onderdeel bewijs hebt:

- codebestanden (PHP/HTML/CSS/SQL);
- ingevuld testoverzicht;
- korte bugfix-notities (probleem → oorzaak → oplossing);
- minimaal 3 schermafbeeldingen van werkende onderdelen;
- korte reflectie.

Als bewijs ontbreekt, kan dat criterium niet hoger dan “beperkt” beoordeeld worden.

---

## Opdrachten

Voer alle opdrachten uit in jouw database: `webshop_<gebruikersnaam>`.

### Opdracht 1 - Testplan afronden

Maak een tabel met minimaal 10 tests:

- actie;
- verwachte uitkomst;
- werkelijke uitkomst;
- verbeteractie.

### Opdracht 2 - Bugfixronde

Los minimaal 3 gevonden problemen op en noteer:

1. wat fout ging;
2. oorzaak;
3. oplossing.

### Opdracht 3 - Reflectie

Beantwoord kort:

1. Wat heb je nu onder de knie?
2. Waar wil je nog beter in worden?
3. Welke stap in dit blok was voor jou de grootste sprong?

---

## Check je begrip

1. Waarom test je ook foutscenario's?
2. Waarom moet je bewijs per criterium verzamelen?
3. Wanneer kun je op een criterium “uitstekend” scoren?

---

## Samenvatting

- Een goed project is gebouwd, getest en aantoonbaar onderbouwd.
- De rubric bepaalt waarop je beoordeeld wordt.
- Zonder bewijs geen hoge beoordeling.
