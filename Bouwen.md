Tijdens de development-lifecycle heb ik HTML, CSS, en JS toegepast in de bouwcycle van de webtechnologie.


HTML Structuur (FILTER MENU) : 
De 'asdie'element wordt gebruikt om een ​​filternavigatie te maken.
Er is ook een lijst (ul) Elk lijstitem bevat een invoerelement met een typeattribuut ingesteld op "checkbox". De invoerelementen hebben respectievelijk de klasse "easy-checkbox" en "hard-checkbox". Deze klasse worden gebruikt om met javascript the checkbox te selecteren.

```<!-- Aside menu select checkbox -->
      <aside class="filter-nav">
        <h1>Filter:</h1>
        <div class="filter-inner">
          <div class="select-btn">
            <span class="btn-text"
              ><i class="fa-regular fa-hand-holding-seedling"></i
              >Verzorging</span>
            <span class="arrow-dwn">
              <i class="fa-solid fa-chevron-down"></i>
            </span>
          </div>
          <!-- checkbox easy -->
          <ul class="list-items">
            <li class="item">
                <input type="checkbox" class="easy-checkbox">
                <label for="easy-filter">Makkelijk</label>
              </li>
            <!-- checkbox hard -->
            <li class="item">
              <input type="checkbox" class="hard-checkbox">
              <label for="easy-filter">Moeilijk</label>
            </li>
          </ul>
      </aside>
```

HTML STRUCTUUR ( PLANT CARD)
```
<div class="card-plant easy">
        <img
          src="assets/customer-plants/Peperomia Raindrop VARIEGATA.png"
          class="card-plant-img"
          alt="plant image" />
        <div class="card-plant-overlay">
          <div class="card-plant-content">
            <h1 class="card-plant-title">Peperomia Raindrop</h1>
          
            <a href="/"
              ><button class="card-plant-btn" role="button">
                Plantje Ruilen
              </button></a
            >
          </div>
        </div>
      </div>
```
CSS: (Responsible for the display js checkbox selector click function)
Als een element de klasse "card-plant" heeft, wordt de weergave waarde van 'block als een blok op de pagina weergegeven. Als er meerdere elementen hebt met de class "card-plant", ze elk achter elkaar op hun eigen regel worden weergegeven.

De weergave waarde van "none" betekent dat het element niet op de pagina wordt weergegeven en geen ruimte inneemt.
```
.card-plant. {
  display: block;
}

.easy.active {
  display: none;
}

.hard.active {
  display: none;
}
```

CSS: (Custom Property)
De CSS-variabelen (custom property) weergegeven met behulp van de :root pseudo-class.
```
:root {
  --primary-clr: #4e7141;
  --secondary-clr: #333467;
  --tertiary-clr: #f26f21;
  --white-clr: #fff;
  --radius-value: 5px;
  --text-color: #000;
  --font-name: arial, helvetica, sans-serif;
  --line-height: 1.5rem;
  --font-weight: 500;
  --background-code-clr: #ffffff;
  --box-shadow: 0 2px 2px -2px rgba(0, 0, 0, 0.2);
}
```
JS: (Dropdown click button)
Deze code selecteert een element met de klasse "select-btn" en wijst het toe aan de variabele selectBtn, en het selecteert een groep elementen met de klasse "item" en wijst deze toe aan de variabele items.

Vervolgens wordt een gebeurtenislistener toegevoegd aan het selectBtn-element dat luistert naar een "klik"-gebeurtenis. Wanneer de gebeurtenis "klik" plaatsvindt, wordt de callback-functie uitgevoerd. Deze callback-functie schakelt de "open" klasse op het selectBtn-element.
```
// Responsible for selecting an element from a document by using a CSS selector (Dropdown)

let selectBtn = document.querySelector('.select-btn');
items = document.querySelectorAll(".item");

// console.log(select-btn,items) delete after checking

// Responsible to attach an click (event handler) to an dropdown icon( element.) 
selectBtn.addEventListener("click", () => {
  selectBtn.classList.toggle("open");
});

```
JS: (Multi select checkboxes, to select plants ons care difficulty)
```
Deze code selecteert een groep elementen met de klasse "card-plant" en wijst ze toe aan de variabele plantsCards. Het is ook het selecteren van elementen met de klassen "easy-checkbox" en "hard-checkbox" en deze toewijzen aan respectievelijk de variabelen easyCheckbox en hardCheckbox.

Vervolgens wordt een gebeurtenislistener toegevoegd aan het easyCheckbox-element dat luistert naar een "klik"-gebeurtenis. Wanneer de gebeurtenis "klik" plaatsvindt, wordt de callback-functie uitgevoerd. Deze callback-functie doorloopt elk element in de plantsCards-knooppuntenlijst en controleert of het de klasse "easy" heeft. Als dit het geval is, schakelt het de "actieve" klasse op dat element in.

// Responsible to select all elements with the class "card-plant"
var plantsCards = document.querySelectorAll(".card-plant") 
let easyCheckbox = document.querySelector('input.easy-checkbox')
let hardCheckbox = document.querySelector('input.hard-checkbox')

//  console for debugging purposes
console.log(plantsCards,easyCheckbox,hardCheckbox)

// Responsible for adding an event listener to the easyCheckbox element that listens for a "click" event. 
easyCheckbox.addEventListener("change", () => {
 plantsCards.forEach(plant => {  
    if(plant.classList.contains("easy")) {  // Responsible for looping through each element in the plantsCards node list. 
        plant.classList.toggle("active") // Responsible for checking if it has the class "easy". If it does, it toggles the "active" class on that element.
         }}) 
        })
         
hardCheckbox.addEventListener("change", () => { 
   plantsCards.forEach(plant => {   
    if(plant.classList.contains("hard")) {      
        plant.classList.toggle("active")   
      }}) 
    }) 
```



### Materiaal

- Tutorial  [if you only know one thing about JavaScript, this is what I would recommend](https://css-tricks.com/video-screencasts/150-hey-designers-know-one-thing-javascript-recommend/)
- [MDN QuerySelector](https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector)
- [MDN ClassList](https://developer.mozilla.org/en-US/docs/Web/API/Element/classList) 
- [MDN addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener)