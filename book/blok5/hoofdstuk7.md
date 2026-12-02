# Hoofdstuk 7: Webshopproject - basisopzet en CRUD

## Leerdoelen

In dit hoofdstuk start je met het eindproject: een mini-webshop.

Je leert:

- eisen vertalen naar een databaseontwerp;
- tabellen en relaties opzetten;
- basis-CRUD bouwen voor producten;
- gestructureerd testen tijdens het bouwen.

Aan het einde van dit hoofdstuk heb je een eerste werkende versie van je webshop plus bewijs voor de beoordeling in hoofdstuk 8.

---

## 1. Projectcontext

Je bouwt een webshop waar gebruikers producten kunnen bekijken en beheren.

Minimale onderdelen:

- productoverzicht;
- account aanmaken;
- account verwijderen;
- bestelling plaatsen;
- voorraad bijwerken.

Extra onderdelen:

- verificatie (admin account);
- product verwijderen;
- product toevoegen;
- product aanpassen.

---

## 2. Datamodel

Werk minimaal met:

- `users`
- `artikelen`
- `bestellingen`

Denk vooraf na over:

- primaire sleutels (`id`);
- verplichte velden;
- relaties tussen tabellen.

Een goed datamodel is het fundament van je project en telt mee in de beoordeling.

---

## 3. Bouwstrategie (stap voor stap)

Gebruik deze volgorde:

1. database opzetten;
2. `READ` bouwen (overzichtspagina);
3. `CREATE` toevoegen;
4. `UPDATE` toevoegen;
5. `DELETE` toevoegen.

Zo houd je overzicht en kun je na elke stap testen.

### Testplan: maak dit meteen

Maak nu al een testlijst met verwachtingen:

| Functie   | Actie                   | Verwachte uitkomst       | Werkelijke uitkomst | Status |
| --------- | ----------------------- | ------------------------ | ------------------- | ------ |
| READ      | Data ophalen            | Alle producten zichtbaar |                     |        |
| CREATE    | Nieuw product toevoegen | Nieuw product in tabel   |                     |        |
| UPDATE    | Product aanpassen       | Aanpassing zichtbaar     |                     |        |
| DELETE    | Product verwijderen     | Product weg uit tabel    |                     |        |
| Validatie | Leeg veld versturen     | Foutmelding              |                     |        |

---

## 4. Waarop word je al beoordeeld in hoofdstuk 7?

Deze onderdelen zijn straks onderdeel van de rubric:

1. **Artikelen tonen (READ):** overzicht werkt en bevat naam, prijs en voorraad.
2. **Opslaan artikel (CREATE):** formulier voegt een artikel correct toe.
3. **Wijzigen artikel (UPDATE):** aanpassen werkt en is zichtbaar in het overzicht.
4. **Verwijderen artikel (DELETE):** verwijderen werkt veilig (met bevestiging).
5. **Voorraadbeheer:** voorraad wordt correct opgeslagen en bijgewerkt.
6. **Logische layout en duidelijke knoppen:** pagina is bruikbaar en overzichtelijk.
7. **PHP-codekwaliteit:** code is leesbaar en logisch opgebouwd.

### Bewijs dat je moet bewaren

Bewaar tijdens het bouwen:

- je datamodel (schets of tabeloverzicht);
- SQL voor `INSERT`, `UPDATE` en `DELETE`;
- ingevuld testplan;
- korte notities van bugs en oplossingen.

Dit materiaal gebruik je in hoofdstuk 8 voor je definitieve inlevering.

---

## Opdrachten

Voer alle opdrachten uit in jouw database: `nimmastream_<gebruikersnaam>`.

### Opdracht 1 - Ontwerp

Maak een schema van je tabellen met kolommen, datatypes en relaties.

### Opdracht 2 - Basisfunctionaliteit

Bouw een productoverzicht met minimaal:

1. productnaam;
2. prijs;
3. voorraad.

### Opdracht 3 - Product toevoegen

Maak een formulier waarmee je nieuwe producten invoegt.

### Opdracht 4 - Product wijzigen en verwijderen

Voeg knoppen of links toe voor:

1. product bewerken;
2. product verwijderen (met bevestiging).

### Opdracht 5 - Kwaliteitscontrole

Controleer en noteer:

- werkt elke CRUD-functie;
- kloppen foutmeldingen;
- blijft de pagina bruikbaar bij foute invoer.

---

## Check je begrip

1. Waarom begin je bij een datamodel?
2. Waarom bouw je eerst `READ` en daarna pas bewerken/verwijderen?
3. Welke velden zijn essentieel voor een product?
4. Welk bewijs moet je nu al bewaren voor de eindbeoordeling?

---

## Samenvatting

- Een goed project begint met ontwerp.
- CRUD bouw je het best stapsgewijs.
- Door tussentijds te testen voorkom je fouten aan het einde.
- Alles wat je nu bouwt, levert direct bewijs voor de rubric in hoofdstuk 8.

## Huiswerk

Lever een eerste werkende versie op met:

- productoverzicht;
- toevoegen;
- wijzigen;
- verwijderen;
- ingevuld testplan (eerste versie);
- korte notitie van wat nog ontbreekt.
