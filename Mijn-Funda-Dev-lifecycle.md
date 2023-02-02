# Mijn Funda
## Analyse
Tijdens de briefing van de opdrachtgever waar wij alle informaties over te opdracht hebben gekregen en begrepen, we hebben apart via email een figma bestand gekregen waar kan je duidelijk zien hoe hun huidige website is gebouwd. <br>

**Opdracht** was een herbouwde object detail pagina maken. <br>
Na de briefing van de opdrachtgever **Lars** begon ik met een debriefing te schrijven. Zie hieronder: <br>

<img src="https://user-images.githubusercontent.com/112857932/216183293-52f8470d-1b33-4131-9723-9d95a936a7ea.png" width="100%">

## Ontwerpen
-- Ik begon gelijk met een mobile versie schets van de pagina die ik wilde bouwen, zie hieronder: <br>
### 📸 - First attempt  

<img src="https://user-images.githubusercontent.com/112857932/216185473-95c8bf79-bae6-4a96-93f8-eaf26d2bf27e.jpeg" width="24%">
<img src="https://user-images.githubusercontent.com/112857932/216185549-268239c0-e767-4752-be70-546c899065fa.jpg" width="26%">

### 📸 - last attempt (WireFlow)

<img src="https://user-images.githubusercontent.com/112857932/216401327-a466c98a-548c-4287-ad0c-b98c5b73a3fc.jpg" width="27%">

<br>

-- Ik heb eingelijk de figma bestand die wij van de opdrachtgever hadden gekregen gebruikt.

## Bouwen
### ImageSlider
De uitdaging was om een _imageSlider_ te bouwen, daarom had ik Cyd voor hulp gevraagd en een goede bron gekregen, daardoor kon ik eentje bouwen (code stellen). Zie code hieronder: <br>

Css
```Css
.swiper-slide {
  text-align: center;
  font-size: 18px;
  /* Center slide text vertically */
  display: -webkit-box;
  display: -ms-flexbox;
  display: -webkit-flex;
  display: flex;
  -webkit-box-pack: center;
  -ms-flex-pack: center;
  -webkit-justify-content: center;
  justify-content: center;
  -webkit-box-align: center;
  -ms-flex-align: center;
  -webkit-align-items: center;
  align-items: center;
}

.swiper-slide img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```
JavaScript
```Js
  var swiper = new Swiper(".mySwiper", {
    navigation: {
      nextEl: ".swiper-button-next",
      prevEl: ".swiper-button-prev",
    },
  });
```
### Accordion
Ik heb ook een **Accordion** gebruikt die Funda niet heeft op hun huidige website

Html
```Html
      <button class="accordion">Overdracht</button> 
      <div class="panel">
        <p>Vraagprijs per m² : € 259.000 kosten koper</p>
        <hr size="1" width="90%" color="gray" />
        <p>Vraagprijs per m²: € 3.012</p>
        <hr size="1" width="90%" color="gray" />
        <p>Aangeboden Sinds: 6 weken</p>
        <hr size="1" width="90%" color="gray" />
        <p>Status: Beschikbaar</p>
        <hr size="1" width="90%" color="gray" />
        <p>Aanvaarding: In overleg</p>
      </div>
```
JavaScript
```Js
var acc = document.getElementsByClassName("accordion");
var i;

for (i = 0; i < acc.length; i++) {
  acc[i].addEventListener("click", function() {
    this.classList.toggle("active");
    var panel = this.nextElementSibling;
    if (panel.style.display === "block") {
      panel.style.display = "none";
    } else {
      panel.style.display = "block";
    }
  });
}
```
## Integreren
Mijn Website is online te vinden op mijn GitHub account.

## Testen
### Lighthouse
Ik heb een lighthouse test gedaan, zie resultaat hieronder: <br> <br>
<img src="https://user-images.githubusercontent.com/112857932/216191636-69dc6dd9-0a92-4e7b-a26b-dbde589798fc.png" width="30%">

-- Mijn lighthouse Score is te laag vind ik, ik had niet genoeg tijd om alle problemen te kunnen oplossen voor het inlever datum, ik ging door met het bouwen van mijn website tot de laatste moment en daarna gelijk mijn werk ging presenteren. <br>

-- Ik heb probeerde zoveel mogelijk feedback gekrijgen die ik voor de volgende projecten kan vermijden. Heb ik ook gekregen van een Funda Frontender. **Feedback** kan je hier vinden: https://github.com/iBadr49/MijnFunda-object-detail-page/issues. 

### ToetsenBoard
Doormiddel van de **tab** toets kon ik overal op de website komen. Je kon knoppen bedienen en gebruiken door de Enter knop op het toetsenbord. Alle interacties konden dus worden gebruikt door het toetsenbord. Misschien kan ik ook een focus state toevoegen op precies te weten waar je bent zonder Enter te klikken.



