Welkom bij de wiki van fix-the-flow-ui-events, waar ik probeer leuke interacties te maken door middel van HTML, CSS & JavaScript.

Een kleine cheatsheet voor mijzelf en anderen:

```JavaScript

Mouse = { onclick, oncontextmenu, ondblcick, onmousedown, 
onmouseenter, onmouseleave, onmousemove, onmouseover, onmouseout, onmouseup }

Keyboard = { onkeydown, onkeypress, onkeyup }

Frame = { onabort, onbeforeunload, onerror, onhashchange, onload, onpageshow, onpagehide, onresize, onscroll, onunload }

Form = { onblur, onchange, onfocus, onfocusin, onfocusout, oninput, oninvalid, onreset, onsearch, onselect, onsubmit }

Drag = { ondrag, ondragend, ondragenter, ondragleave, ondragover, ondragstart, ondrop }

Animation = { animationend, animationiteration, animationstart }

Media = { onabot, oncanplay, oncanplaythrough, ondurationchange, onended, onerror, onloadeddata, onloadedmetadata, onloadstart, onpause, onplay, onplaying, onprogress, onratechange, onseeked, onseeking, onstalled, onsuspend, ontimeupdate, onvolumechange, onwaiting }

Miscellaneous = { transitionend, onmessage, onmousewheel, ononline, onoffline, onpopstate, onshow, onstorage, ontoggle, onwheel, ontouchcancel, ontouchend, ontouchmove, ontouchstart }

```



De inhoudsopgave:

## Interactie / Schets 1
In deze interactie heb ik gebruik gemaakt van een `click event`. Wanneer er geklikt wordt op het element 'Interface' dan **fade** het element **out** naar beneden, daarna **fade** het element van boven **in**.

In de CSS heb ik gebruikt van een `@keyframe` die het element verplaatst op de Y-axis met behulp van `transform: translateY(-4rem);`, daarbij veranderd de `opacity: 1;` naar `opacity: 0;`.

In de JavaScript gebruik ik de classnames als variabel namen: `interface.addEventListener("click", interfaceHandler);`.

<image src="https://user-images.githubusercontent.com/64197688/212627259-c6b19666-4a1d-4f52-8f14-dcb98ecb664c.png" width="400px">

## Interactie / Schets 2 
In deze interactie heb ik gebruik gemaakt van een `mousedown event`. Wanneer het element voor ingedrukt word veranderd de kleur van het element. 

In de CSS heb ik een class met `background-color: var(--magenta);`. Deze zal getoggled worden m.b.v JavaScript.

In de JavaScript heb ik gebruik gemaakt van `events.addEventListener("mousedown", eventsHandler);` om de eventlistener te koppelen aan het element.

<image src="https://user-images.githubusercontent.com/64197688/212627284-8428c253-65fc-4ceb-ab49-6197d4f5eeb1.png" width="400px">

## Interactie / Schets 3
In deze interactie heb ik gebruikt gemaakt van een `click event` en ik heb met behulp van een if-statement gekeken op welk element de focus zat en welke niet. Deze werkt met het klikken of tabben over elementen. Elk element dat niet gefocust is wordt geblurred. Het element dat op dat moment gefocust heeft geen blur effect.

In de CSS heb ik een class aangemaakt die een filter op een element zet met `filter: blur(2px);`.

In de JavaScript gaat het er complexer aan toe. Met een `for loop` iterate ik door alle `<a>` elementen heen. Hier check ik eerst of het `id` gelijk is aan `#and`, zodat deze niet geblurred wordt. Alle id's waar dit niet gelijk aan is mogen geblurred worden. 
Ik let ook op waar de focus ligt. Met tabben kan ik dan ook leuke interactie maken. In dit geval kijk ik met `document.activeElement` waar de focus ligt op een element.

<image src="https://user-images.githubusercontent.com/64197688/212627336-02350743-d833-4681-89ab-bac43fd25902.png" width="400px">

## Interactie / Schets 4
In deze interactie beweegt het element naar rechts en links voor een oneindige tijd.

In de CSS heb ik een `@keyframe` die ervoor zorgt dat het element met `transform: translateX(100%)` naar rechts en naar links verplaatst.
De iteration count is `infinite`.

<image src="https://user-images.githubusercontent.com/64197688/212627338-60b02fd6-73ba-4fcd-917a-f7ddaab73064.png" width="400px">

## Interactie / Schets 6
In deze interactie heb ik het `mouseover event` gebruikt in JavaScript. Als de mouseover event getriggered wordt dan roteert het element 360 graden rechtsom. Eigenlijk een soort :hover, maar dan in JavaScript.

In de CSS heb ik een `@keyframe` gemaakt waar een `transform: rotate(360deg);` in staat. De animatie duurt 0.5 seconde.

In de JavaScript heb ik een `wireflow.addEventListener("mouseover", rotateElement);`. Hier zet ik de class op het element wanneer er over het element gehovered wordt. Het scriptje zit zo in elkaar, dat wanneer je een enkele keer erover heen hovered, het element de class behoudt en eigenlijk voor altijd zal blijven roteren. Totdat je de class toggled door er weer over heen te hoveren.

<image src="https://user-images.githubusercontent.com/64197688/212627331-6dc453c0-9c6a-456a-a411-0841bd2bdebd.png" width="400px">

## Interactie / Schets 7
In deze interactie maak ik gebruik van een `keyup` event. Wanneer het element geselecteerd is en er een willekeurige toets ingedrukt en losgelaten wordt. Dan zal een actie worden uitgevoerd worden. Het element verschuift naar links en naar rechts en veranderd tegelijkertijd van kleur.

In de CSS heb ik een `@keyframe` aangemaakt waar een `transform` ervoor zorgt dat de positie op de X-axis veranderd wordt. Ook verandert de kleur op de helft van de animatie.

In de JavaScript heb ik een keydown event listener gedefiniëerd;

`keydown.addEventListener('keydown', keydownHandler)` <br>
`keydown.addEventListener('animationend', keydownHandler)`

Ik wacht ook tot de animatie over is voordat het opnieuw uitgevoerd kan worden.

<image src="https://user-images.githubusercontent.com/64197688/214277524-91230183-d582-4284-b482-53606d139957.png" width="400px">

## Interactie / Schets 8
In deze interactie heb ik een longpress gemaakt. Als de knop voor minstens twee seconden lang wordt ingedrukt, dan wordt er een actie uitgevoerd.
Het element roteert 360 graden op de Y-Axis.

In de CSS heb ik een `@keyframe` gemaakt. In deze korte timeline wordt de kleur van het element aangepast en roteert het op de Y-axis.

In de JavaScript heb ik een; `states.addEventListener("mousedown", function() {` - Mousedown event. In dit event check ik ook of de knop wordt ingedrukt voor minstens twee seconden. Zo niet, dan wordt de `timeout` gereset.

<image src="https://user-images.githubusercontent.com/64197688/212627330-10c8147f-4a8d-47de-a2a6-ffda57b5f2ee.png" width="400px">


## Interactie / Schets 9
In deze interactie heb ik gebruik gemaakt van een Doubleclick event. Na het dubbelklikken op het element komt er een tekstwolkje net een tekstje er in tevoorschijn.

In de CSS heb ik een class .cloud waar wat kleine vormgeving op gestyled is.

In de JavaScript heb ik paar regels geschreven. Ik heb een eventlistener die kijkt naar een `dblclick` event. 
- `labels.addEventListener("dblclick", () => {`

In deze functie wordt ook een beetje styling toegepast op het element die zichtbaar wordt nadat er een doubleclick event plaatsvindt.

<image src="https://user-images.githubusercontent.com/64197688/212627324-90ce6817-9e05-488f-a858-93cd6db9fc2b.png" width="400px">

## Interactie / Schets 10
In deze interactie maak ik gebruik van een keyup event listener. Na het selecteren van het element is zal na het indrukken van een toets, een actie uitgevoerd worden. Deze actie laat het element vervolgens naar boven, naar beneden en zijn oorspronkelijke plek verplaatsen.

In de CSS heb ik een `@keyframe` die ervoor zorgt dat het element beweegt over de X-axis. De kleur van het element wordt ook veranderd op de helft van de animatie.

In de JavaScript heb ik een `keyup EventListener` die ervoor zorgt dat wanneer een toets wordt ingedrukt, er een actie wordt uitgevoerd op het element.
Dit werkt alleen als het desbetreffende element geselecteerd is.
<img src="https://user-images.githubusercontent.com/64197688/214277583-f637d5d1-16d7-4571-9e33-9ef238a6c9e7.png" width="400px">

