## Moeilijkheden

<!-- ### Hooks


### Lifecycle methods bij Hooks
-->

### `<g>`
Ik maakte 2 groups (`<g>`) aan in mijn datavisualisatie waardoor de mapdots achter de map belandden. Wanneer ik ging inzoomen in de map, zoomde de map wel in maar niet de mapdots. Nader in discussie te zijn geweest met de jongens van mijn Support Group, kwam ik erachter dat ik dus 2 `<g>`'s had gemaakt waarin in de ene de mapdots zaten en in de ander de map projectie.

<img src="./img/2-g.png"  width=700px/>

Toen ben ik als een leeuw die op ze prooi afgaat in de code gedoken en opgezocht waar ik een nieuwe `<g>` aanmaak. Ik kwam erachter dat ik inderdaad een nieuwe g aanmaakte. Ik heb de `.append('g')` veranderd naar `.select('g')`. Nadat ik dit veranderd had, is mijn hele datavisualisatie gaan werken en zag ik de mapdots op de map en als ik ging inzoomen, dan zoomde ook de mapdots in. ✅