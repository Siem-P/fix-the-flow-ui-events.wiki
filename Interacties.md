# Interactie 1

Dit is de eerste interactie die ik ging maken. De Javascript is duidelijk en volgens de drie belangrijke stappen ben ik de interactie gaan programmeren.
Eerst heb ik de CSS geschreven en toen uitgetest door de class op het element te zetten. Dit werkte en daarna heb ik de class gekoppeld aan Javascript. Ik heb ervoor gekozen om met classnames te werken, omdat ik dat overzichtelijker vond werken. Ik heb wel geprobeerd om met directe selectoren te werken, hier moest ik meer bij nadenken. 

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie


<hr>

# Interactie 2

Voor deze interactie wilde ik een `"mousedown"` event gebruiken.
```JS
events.addEventListener("mousedown", eventsHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
background-color: var(--magenta);
```

Foto van interactie

<hr>

# Interactie 3

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

H
Foto van interactie

<hr>

# Interactie 3

Voor deze interactie wilde ik een `"click"` event gebruiken en aan elk `<a>` element een random class geven.
Deze interactie vond ik erg leuk om te maken, omdat ik steeds met moeilijke ideeën kwam. 
Ik heb een array aangemaakt met daarin de classes die iets betekenen binnen mijn CSS.
Daarna een functie voor de iteratie door de array. Pak een willekeurige class en zet die op een `<a>` element in HTML.



```JS
interface.addEventListener("click", randomizerFun);

function getRandomElement(array) {
  return array[Math.floor(Math.random() * array.length)];
}

// Function for distributing classes
function randomizerFun() {
  // Distribute the classes to the elements
  for (var i = 0; i < elements.length; i++) {
    elements[i].classList.add(getRandomElement(classes));
  }
  // setTimeout for removing all classes from the <a> elements
  setTimeout(() => {
    let elements = document.querySelectorAll("a");
    for (var i = 0; i < elements.length; i++) {
      elements[i].removeAttribute("class");
    }
  }, 5000);
}
```

Hiervoor heb ik geen CSS gebruikt

Foto van interactie


<hr>

# Interactie 4

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie

<hr>

# Interactie 5

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie


<hr>

# Interactie 6

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie


<hr>

# Interactie 7

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie


<hr>

# Interactie 8

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie

<hr>

# Interactie 9

Voor deze interactie wilde ik een `"click"` event gebruiken.
```JS
interface.addEventListener("click", interfaceHandler);
```

In de CSS heb ik een trucje uitgevoerd met 
```CSS
transform: translateY(); 
```

Foto van interactie 