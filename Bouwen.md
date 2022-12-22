Bij Kenmerken staat welke technieken zijn gebruikt en hoe. Wat is de HTML structuur? Wat zijn de belangrijkste dingen in CSS? Wat is er met Javascript gedaan en hoe? Misschien heb je een framwork of library gebruikt? 



HTML Structuur (FILTER MENU) : 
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

HTML STRUCTUUR (FOR PLANT CARD)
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
// Responsible for the multi-select checkboxes, to select plants on care difficulty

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