# Packages
Packages, of libraries, zijn tools om je app en/of development proces beter te laten verlopen. Op het moment dat je deze packages installeert (via [NPM](https://www.npmjs.com/)), komen ze in de `package.json` van je project te staan. Ze komen dan in de lijst van `dependencies` of `devDependencies` te staan. `dependencies` is de lijst van de packages die voor de **applicatie** zijn en de `devDependencies` zijn de packages die voor het **development proces** zijn. Hieronder een voorbeeld van hoe zo'n package.json eruit ziet met zijn packages.

###### Voorbeeld package.json met (dev)dependencies
<img src="https://miro.medium.com/max/719/1*jmc7vMUjN_vIO2zq7S-YVw.png" alt="" width=600px>

_[Bron afbeelding](https://medium.com/javascript-in-plain-english/the-basics-of-package-json-e8c85df55611)_


Het installeren van dependencies gaat bij devDependencies even iets anders dan bij normale dependencies. Je moet er dan namelijk `--save-dev` achterzetten, omdat je wil dat deze package in de **dev**Dependencies ge-**save**t wordt.

## ESlint
Dit is een devdependencie (tool om het developen makkelijker te maken) om ervoor te zorgen dat je code overzichtelijk èn consistent blijft. Wat ik erg nice vind aan deze package, is dat je hem helemaal kan configureren naar hoe jij hem wilt hebben. Oftewel: wat bij jou als developer past.

###### Installeer command
```
npm install --save-dev eslint
```

## nodemon
Deze package is een devDependencie die zorgt voor het automatisch reloaden van de applicatie in de broswer. Op het moment dat je een aanpassing maakt in je applicatie en hem opslaat, wordt de applicatie automatisch gerefresht. Dat is handig voor de developer, anders moet hij telkens naar de browser gaan om zelf handmatig te refreshen en dat kost tijd. En 🕒  = 💰 .


###### Installeer command
```
npm install --save-dev nodemon
```

## styled components
Deze package heb ik geïnstalleerd, omdat ik het een erg fijne tool vind om mijn componenten ermee te stylen. De styling gebeurt precies zoals plain CSS dat ook doet. De styling bevindt zich binnen in het component zelf, dus je hebt gelijk alles bij elkaar. Bovendien genereert deze package ook unieke 'classnames'. Hierdoor zal het nooit in conflict raken met overige styling van de applicatie. De toepassing van deze package kan je [hier](https://github.com/ralfz123/frontend-applications/wiki/Code-Conventies#styling) zien.
```
npm install --save styled-components
```

# Code consistency

## Components
### Introductie component
Op het moment dat ik een introductie wil laten zien op de website, maak ik dit aan in een losse component bestand. Ik doe dit, omdat ik de introductie maar een keer laat zien op de website. Daarom zie ik geen reden om dit dynamisch te maken. Echter is de manier hoe ik het nu doe alleen maar super clean.

Code van de introductie:
```javascript
import React from 'react';

function Intro() {
	return (
		<div className='layout-block'>
			<h2>De auto in de stad</h2>
			<p>
				Er gebeurt zoveel in de stad met auto's dat ik het soms even
				niet meer kan volgen. Ongeluk hier, brand daar, aanrijding daar,
				nieuwe auto-showroom hier, nieuwe laadpalen daar. Over dat
				laatste kreeg ik tijdens de debriefing al een apart
				onderbuikgevoel. Ik vind dat zo interessant, omdat het een
				actueel onderwerp is dat steeds meer aan bod komt. Maar, al die
				laadpalen, wanneer worden die gebruikt en worden ze wel àllemaal
				gebruikt? Dat zijn vragen die ik in deze datastory zal
				belichten. In deze datastory zal ik omgeving Hilversum als focus
				hebben, omdat mijn dataset op die omgeving gefocust is.
			</p>
		</div>
	);
}

export default Intro;

```

### Beschrijving bij datavisualisatie
Dit is tekst dat ik gelijk wil laten zien wanneer de dataviz is geladen, dus ik zet puur de tekst van de beschrijving van de datavisualisatie in de return in een `<p>`. Dat doe ik zo:

```javascript
return (
		// <div className='layout-block'></div>
		<>
			<g className='parent' ref={parent}></g>
			<div className='layout-block'>
			<h3>Moment van de dag</h3>
				<FilterButton value='Overdag' />
				<FilterButton value="'s Avonds" />
			</div>
			<div className='layout-block'>
			<h3>Status laadpalen</h3>
				<FilterButton value='Beschikbaar' />
				<FilterButton value='Bezet' />
			</div>
			<div className='layout-block'>
				<h2>Beschrijving</h2>
				<p>
					Dit is data van een API endpoint dat bijhoudt hoeveel
					laadpalen er per parkeergebied (denk aan parkeerterein) of
					parkeermogelijkheid (denk aan een straat) bezet en
					beschikbaar zijn. Hoewel dit een live API is, heb ik
					handmatig op twee interessante tijdstippen de data
					gekopieerd. Dat zijn de tijdstippen 08:00u 's ochtends en
					20:00u 's avonds. De dag dat deze data is gemeten is op een
					doordeweekse dag (dinsdag). Ik heb voor deze tijdstippen
					gekozen, omdat ik ze vrij interessant vond. Ik wilde een
					goede onderscheid maken tussen ochtend en avond, dus daarom
					heb ik voor 08:00u en twaalf uur later 20:00u gekozen. Dit
					zijn juist de momenten wanneer iedereen ongeveer naar
					zijn/haar werk gaat en wanneer iedereen thuis is. Een
					toekomststreven zou zijn dat ik nog een dag uit het weekend
					pak om deze dag te vergelijken met de doordeweeks dag. Dat
					zou nog behoorlijk interessant kunnen worden. Al met al,
					door deze datavisualisatie komen er interessante inzichten
					uit die ik hieronder bespreek. Beste inzoom transform
					values:
					transform="translate(-5409.990278326705,-2739.821940846097)
					scale(12.357011994069868)"
				</p>
			</div>
		</>
	);
```

### Button component
Ik vind het niet netjes om zomaar een html element (van een formulier) in een component van een deel van de site te zetten. Dus zo:
```javascript
<input value='dag' />
```

Daarom vind ik het veel netter om losse elementen zoals buttons, inputs en labels in een aparte component te maken en dat component inladen in het desbetreffende component waar je hem wil gaan gebruiken.

Hier maak ik de button in een los component:
```javascript
import React from 'react';
import styled from 'styled-components';

// Styling - input
const StyledInput = styled.input`
	cursor: pointer;
`;

// Styling - label
const StyledLabel = styled.label`
	cursor: pointer;
	font-size: 1rem;

    /* Hover - label */
	:hover {
		text-decoration: underline;
		cursor: pointer;
		color: rgb(53, 80, 50);
	}
`;

// Create the Buttons
function FilterButton({ value }) {
	return (
		<>
			<StyledInput type='radio' id={value} name={value} value={value} />
			<StyledLabel for={value}>{value}</StyledLabel>
		</>
	);
}

export default FilterButton;
```


Hier zet ik de gemaakte Button in een ander component:
```javascript
function Dataviz({ node }) {
	const parent = useRef(node);
	console.log(parent);
	useEffect(() => {
		createMapPlot();
	});

	return (
		<>
			<g className='parent' ref={parent}></g>
			<FilterButton value='Overdag' />
			<FilterButton value="'s Avonds" />
		</>
	);

...code that creates the dataviz...
}
```

### Styling
De input-elementen, die in losse componenten zitten, style ik door middel van `styled-components`. Dit gaat op een overzichtelijke manier. De code ziet er als volgt uit:
```javascript
import React from 'react';
import styled from 'styled-components';

const StyledInput = styled.input`
    cursor: pointer;
`

const StyledLabel = styled.label`
    cursor: pointer;
    font-size: 1rem;

    :hover {
        text-decoration: underline;
	cursor: pointer;
        color: rgb(53, 80, 50);
    }
`

function Button({value}) {
	return (
		<>
		   <StyledInput type='radio' value={value} />
                   <StyledLabel htmlFor={value}>{value}</StyledLabel>
		</>
	);
}

export default Button;
```
