# Bouwen

Tijdens het bouwen heb ik technieken gebruikt die wij geleerd hebben de afgelopen weken. Ik heb een javascript gebruikt om een class toe te voegen. 

Hierbij een aantal code voorbeelden:

 ```js
let products = document.querySelector(".products");
let popUpContainer = document.querySelector(".pop-up-container");

products.addEventListener("click", toggle);

function toggle() {
  popUpContainer.classList.toggle("togglethis");
}
```

```css

@keyframes product {
  from {
    transform: translateX(-100%);
  }
  to {
    transform: translateX(0%);
  }
}
```

Voor deze animatie gebruik ik keyframes om deze vanaf een bepaalde plaats in te laten komen. 