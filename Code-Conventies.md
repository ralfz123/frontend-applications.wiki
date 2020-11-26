# Packages e.d.
Packages, of libraries, zijn tools om je app en/of development proces beter te laten verlopen. Op het moment dat je deze packages installeert (via [NPM](https://www.npmjs.com/)), komen ze in de `package.json` van je project te staan. Ze komen dan in de lijst van `dependencies` of `devDependencies` te staan. `dependencies` is de lijst van de packages die voor de **applicatie** zijn en de `devDependencies` zijn de packages die voor het **development proces** zijn. Hieronder een voorbeeld van hoe zo'n package.json eruit ziet met zijn packages.

###### Voorbeeld package.json met (dev)dependencies
<img src="https://miro.medium.com/max/719/1*jmc7vMUjN_vIO2zq7S-YVw.png" alt="" width=600px>

_[Bron afbeelding](https://medium.com/javascript-in-plain-english/the-basics-of-package-json-e8c85df55611)_


Het installeren van dependencies gaat bij devDependencies even iets anders dan bij normale dependencies. Je moet er dan namelijk `--save-dev` achterzetten, omdat je wil dat deze package in de **dev**Dependencies ge-**save**t wordt.

## ESlint
Dit is een devdependencie (tool om het developen makkelijker te maken) om ervoor te zorgen dat je code overzichtelijk èn consistent blijft.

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
Deze package heb ik geïnstalleerd, omdat ik het een erg fijne tool vind om mijn componenten ermee te stylen. De styling bevindt zich binnen in het component zelf, dus je hebt gelijk alles bij elkaar. Bovendien genereert deze package ook unieke 'classnames'. Hierdoor zal het nooit in conflict raken met overige styling van de applicatie. De toepassing van deze package kan je [hier](https://github.com/ralfz123/frontend-applications/wiki/Code-Conventies#styling) zien.
```
npm install --save styled-components
```

# Code consistency

## Components
Op het moment dat ik een introductie wil laten zien op de website, maak ik dit aan in een losse component bestand. Ik doe dit, omdat ik de introductie maar een keer laat zien op de website. Daarom zie ik geen reden om dit dynamisch te maken. Echter is de manier hoe ik het nu doe alleen maar super clean.

### Informatie bij datavisualisatie
Dit component laadt automatisch in wanneer de datavisualisatie ook inlaadt. Dit wordt dus een dynamische component.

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
