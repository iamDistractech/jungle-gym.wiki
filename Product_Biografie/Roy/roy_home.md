Deze pagina is voor de product biografie van het project JungleGym. In deze pagina wordt het proces, iteraties en werkwijze beschreven. Ook schetsen, testen en code voorbeelden worden deel van deze pagina.


## Inhoudsopgave

- [Week 1](#week-1)
  - [Gesprek met ALO studenten (opdrachtgever)](#gesprek-met-alo-studenten-(opdrachtgever))
  - [Sprint 1 - Gym spellen filteren](#sprint-1-gym-spellen-filteren)
    - [Maandag 17 mei](#maandag-17-mei)
    - [Dinsdag 18 mei](#dinsdag-18-mei)
    - [Woensdag 19 mei](#woensdag-19-mei)
    - [Donderdag 20 mei](#donderdag-20-mei)
    - [Vrijdag 21 mei](#vrijdag-21-mei)

## Week 1

Toen de eerste week was begonnen van dit project ben ik de opdracht zo goed mogelijk gaan doorlezen om het daarna te bespreken met mijn team. Wij hadden vanaf het begin van dit project besloten om met ze alle in een groep te gaan werken om op deze manier het beste resultaat te krijgen. In de eerste groeps meeting hebben wij met elkaar de opdracht doorgenomen en onduidelijkheden opgeschreven die we in het aankomende gesprek met de opdrachtgevers kunnen vragen.

Tijdens onze eerste groeps meeting hebben wij ook afgesproken dat we het nieuwe framework **Svelte Kit** willen gaan gebruiken. Zelf heb ik hier echter nog geen ervaring mee en zal ik dus een aantal tutorials moeten volgen om hierin mee te komen. Svelte een eigen tutorial waar ze alle features zo goed mogelijk uitleggen. Naast dit is er een actieve Discord voor Svelte waar je met al je vragen naartoe kan gaan. 

[Svelte Discord](https://discord.gg/qa4pnmw)

### Gesprek met ALO studenten (opdrachtgever)

Het eerste gesprek met onze opdrachtgever was een kennismakings gesprek. dit gesprek vond plaats op _Maandag 17 Mei 2021_. Hierin hebben ze ons meer verteld over hun stage in Suriname en hoe ze uiteindelijk op het idee zijn gekomen voor de JungleGym applicatie. Het kwam er op neer dat ze hun stage eerder moesten afronden dan ze eigenlijk hadden gewild door _Corona_. Het was hun opgemerkt dat de vak docenten in Suriname soms moeite hadden met het creëren en geven van lessen. De ALO studenten hielpen tijdens deze stage periode met het maken/geven van de gym lessen.

Toen we van beide kanten een intro hadden gegeven zijn we wat dieper in gegaan op de functionaliteiten die hun hadden opgeschreven in de opdracht. Wij hadden voor ons zelf een aantal vragen opgesteld, maar eerst wilde we graag vanuit hun horen hoe hun ideale applicatie eruit zag om op deze manier te kijken wat wij als groep kunnen gaan produceren.

De vragen die wij hadden opgeschreven waren erg algemeen. In de opdracht werd er goed beschreven wat ze wilde hebben en hadden wij dus al een duidelijk beeld van hoe de applicatie eruit moest zien. Deste langer we bezig zijn in dit project komen er vast wel meer vragen naar boven, maar voor nu waren deze vragen het belangrijkst vanuit dit gesprek

1. **Waar en wanneer wordt de applicatie gebruikt?**

> Notieties: Internet in de jungle (geen wifi). Het internet is niet goed. Te gebruiken wanneer er geen internet is. Veel buiten gebruiken. 
  Zonder internet moeten zij wel iets hebben. Onvoorspelbaar en onbetrouwbaar internet. 
  Side note: Slow 3G instellingen

2. **Waar wordt jullie data vandaan gehaald?**

> Notities: Momenteel een PDF bestand met alle spellen. Alles staat daar in. 12 spellen. Ook willen zij de mogelijkheid om dit zelf aan te passen en toe te voegen.

3. **Op welke devices wordt de applicatie gebruikt?**

> Notities: Mobiel Android Google Chrome. Niet hele nieuwe telefoons. Ook moeten we gaan kijken naar het contrast in de zon. In de Jungle worden deze lessen altijd buiten in de zon gegeven.

### Sprint 1 - Gym spellen filteren

#### Maandag 17 Mei

Nadat wij het gesprek hadden afgerond zijn we met ze vieren in een call gaan zitten om voor ons zelf op te schrijven wat er allemaal is gezegd. Toen we dit gedaan hadden heeft iedereen voor zichzelf een design brief geschreven die we later in de middag samen hebben gevoegd tot een geheel. Deze moest daarna worden opgestuurd naar de opdracht gevers met hierbij een uitnodiging voor een nieuwe meeting.

Tijdens het samenvoegen van onze debriefen hebben we nog goed gekeken naar onze **Job Stories**. Deze wilde we zo goed als klaar hebben, voordat we gingen beginnen met het maken van de applicatie. Hier hebben we een groot deel van de middag aangezeten en uiteindelijk de stories ook ingedeeld met de _MOSCOW_ methode. Ook hebben wij aangegeven welke taken er voor ons _out of scope_ waren. Deze taken zullen open blijven staan voor mensen die later verder gaan met deze applicatie. Hieronder valt het productie waardig maken van het inlog systeem en het maken van een _NativeApp_.

Aan het einde van de middag hebben we als groep de **GitHub** opgezet. We hadden afgesproken dat we met een `development` en `main` branch gingen werken en dan wanneer er aan een nieuwe feature werdt gewerkt zal dit in een `feature/[feature-naam]` branch gedaan worden. Ook gingen we een externe API maken waaruit we de Gym spellen data konden halen. Dit wilde Thijs voornamelijk doen dus hij had hiervoor een branch aangemaakt.

Toen we met alles klaar waren voor vandaag heb ik nog even de tutorial van Svelte erbij gepakt en hierin een aantal hoofdstukken gedaan. Dit vond ik zelf erg handig doordat ik eigenlijk nog niet zo heel veel met Frameworks heb gewerkt. Door deze tutorial weet ik nu de basics van Svelte en kan ik morgen gaan beginnen met coderen in ons project.


#### Dinsdag 18 Mei

Jochem had de algemene installatie gedaan van Svelte en ben dus in de ochtend begonnen om deze door te nemen. Ook hebben we met ze alle bepaalde code conventions afgesproken en deze verwerkt in de `eslint` en `prettier`. Op deze manier kunnen we een fijne werk omgeving creëren en blijft onze code netjes en leesbaar. 

<details>
 <summary>Prettier code conventions</summary>

```
{
	"useTabs": true,
	"singleQuote": true,
	"trailingComma": "none",
	"printWidth": 100
}
```
</details>

<details>
 <summary>Eslint code conventions</summary>

```
module.exports = {
	root: true,
	parser: '@typescript-eslint/parser',
	extends: ['eslint:recommended', 'plugin:@typescript-eslint/recommended', 'prettier'],
	plugins: ['svelte3', '@typescript-eslint'],
	ignorePatterns: ['*.cjs'],
	overrides: [{ files: ['*.svelte'], processor: 'svelte3/svelte3' }],
	settings: {
		'svelte3/typescript': () => require('typescript')
	},
	parserOptions: {
		sourceType: 'module',
		ecmaVersion: 2019
	},
	env: {
		browser: true,
		es2017: true,
		node: true
	}
};
```
</details>

Thijs en Jochem wilde graag de **GitHub** omgeving zo practisch mogelijk opzetten. Hier hebben ze verschillende features toegevoegd die vanuit github kwamen. We maken gebruik van het `project` bord waar alle stories, taken en bugs op komen en daarnaast zijn er templates aangemaakt waardoor we `issues` / `pull requesten` op een consistente manier kunnen aanmaken. Ook zijn Thijs en Jochem bezig geweest met de CI van Github om hier bepaalde functionaliteiten aan toe te voegen om onze workflow nog beter te maken. Ze vertelde ook dat gaande het project verder komt er meer functionaliteiten bij gaan komen.

<img width="1279" alt="Schermafbeelding 2021-05-30 om 10 47 00" src="https://user-images.githubusercontent.com/40355914/120098126-6dd3f680-c134-11eb-8ac0-c43a9294fb15.png">

Ik heb mijzelf bezig gehouden met het designen van het `filter menu`. We hadden als team een algemeen design uitgekozen om hierop verder te itereren. Ik ben variaties gaan maken voor het filter menu om op deze manier wat meer mogelijkheden te krijgen hoe we het menu kunnen gaan maken. Toen ik klaar was hebben we dit als groep besproken en hebben we nog even na zitten praten wat we allemaal fijn vonden en heb ik een uiteindelijk design kunnen maken.

<img width="1440" alt="Schermafbeelding 2021-05-30 om 11 04 21" src="https://user-images.githubusercontent.com/40355914/120098581-00759500-c137-11eb-93c2-c6483fdcc33b.png">

Aan het einde van de middag ben ik dit design gaan maken in ons project. De basis van de overzichts pagina stond al dus kon ik mooi hierop verder werken. Dit heb ik vandaag voor een groot deel afgekregen, maar wilde alleen nog wat extra animaties toevoegen om de `user experience` wat fijner te maken.

#### Woensdag 19 Mei

#### Donderdag 20 Mei

#### Vrijdag 21 Mei

#### Dinsdag 18 Mei

### Reflectie sprint 1

## Sprint 2

## Sprint 3

## Sprint 4

## sprint 5

