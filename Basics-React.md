Er bestaan heel veel verschillende onderwerpen binnen React. Ondanks dat ik wel al enige ervaring heb met React, wil ik toch een aantal onderwerpen uitleggen

## JSX
**J**ava**S**cript**X**ML.   
JSX zal best wel even wennen zijn voor een beginner van React als je van een ander framework komt. Via JSX kan je HTML elementen schrijven in React. JSX maakt dit gemakkelijk mogelijk. Onder water wordt dit via de Virtual DOM van React gedaan.

## Components

## Hooks vs. Classes
Hooks is een nieuwere, nettere en overzichtelijkere manier van het schrijven van classes en state. Binnen React heb je dus vrij de keuze te maken tussen 2 mogelijkheden: Hooks of Classes. Omdat ik al enige ervaring had met Classes, wilde ik nu Hooks leren. 

Hooks lost een aantal problemen op die Classes had, namelijk:
- Side Effects: niet-gerelateerde logica in lifecycle methods kan zich herhalen en dat kan voor onnodige bijwerkingen zorgen.

- Managing State: Het hergebruiken van logica tussen meerdere componenten kan leiden tot diep geneste componenten of _wrapper hell_.

- Optimization: Classes zijn logischerwijs niet optimaal voor compilers.

Verschil Hooks vs Classes in een simpel voorbeeld uitgelegd.
Hooks:
```javascript
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

Classes:
```javascript
class Example extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }

  render() {
    return (
      <div>
        <p>You clicked {this.state.count} times</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Click me
        </button>
      </div>
    );
  }
}
```


## State
Simpel gezegd, is state een object dat alle key-value paren bevatten. State bepaalt hoe je componenten renderen en zich gedragen. Zo laat state toe dat je componenten dynamisch en interactief kunnen zijn.


State moet niet verward worden met props. State managet hetgeen binnenin de component en `props` is hetgeen wat wordt meegeleverd naar het component.

## `props`

***
## Bronnen:
- React artikel over Hooks en Classes, [_Medium.com_](https://medium.com/better-programming/react-hooks-vs-classes-add2676a32f2)