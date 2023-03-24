## canvas
Toen ik begon met het bouwen van mijn website zocht ik eerst op hoe ik physics moet toevoegen. Ik zocht op hoe je ballen laat stuiteren, als resultaat kreeg ik allemaal voorbeelden van mensen die dit in een canvan doen. Zo ik ben begonnen met mijn ontwerp te maken, alles lukte behalve de canvas onderdeel. de styling hierop werkte niet zoals ik wilde. Toen ik de styling goed had kwam krijn naar mij te en zij dat ik het niet in een canvas moet doen. Als je het doen moet je met javascript herkennen als je boven een stip zit en er dan op te klikken, dat is niet handig en volgen mij ook niet toegankelijk. zo heb ik de canvas verandert naar een section en allemaal knoppen gemaakt die de bolletjes worden.

## bolletjes
De bolletjes zijn allemaal knoppen voor alle members van mijn klas, hiervoor heb ik een voor each loop gebruikt om de hoeveelheid in te laden. Ik heb ook een if statement geschreven voor de mensen die geen profiel foto hebben. 

```js
<section class="squad">
    <% const colors=[ '#ed7300' , '#911833' , '#d9e021' , '#00a99d' , '#0200a9' , '#00e019' , ] %>

      <% squad.members.forEach(member=> { %>
        <button data-id="<%= member.id %>" class="member card-trigger"
          style="--size:<%= member.githubRepositories %>;--bg-color:<%= colors[Math.floor(Math.random() * colors.length)] %>">

          <% if (member.avatar) { %>
            <img src="<%= member.avatar %>"
              alt="De avatar van <%= member.name %> <%= member.preflex %><%= member.surname %>" />
            <% } else { %>
              <img src="./links/avatar-placeholder.png" alt="placeholder avatar" />
              <% } %>
        </button>
```
Je ziet ook dat ik een `const colors` heb gemaakt, deze set de variabel die ik heb naar die kleuren en vervolgens laad ik ze random in op een `button`. Ook zie je dat ik het zelfde doe voor de size van mijn bolletjes, het is zo gemaakt dat ze een random formaat hebben en de formaat word bepaald door `fake` github repositories. Het idee is dat hoe meer repo's je heb de groter jou bolletje is in tegenstelling tot de anderen. Hiermee heeft [Krijn Hoetmer](https://github.com/krijnhoetmer) me geholpen.

## dialog
Om de balletjes info te bekijken wilde ik een dialog gebruiken. Deze heb ik al bij mijn vorige project mooi gemaakt en kon deze goed herbruiken door de gelimiteerde tijd die we hebben. Ik dacht dat ik een dialog plaats en deze dan de content inlaad van een bepaalde butten id, maar cid zij dat het makkelijker is als ik het in de voor each loop zet. daarna ben ik begonnen met de data in te laden in de dialog. 
```js
<dialog class="card" id="<%= member.id %>">
          <div class="inline">
            <div class="card-intro">
              <% if (member.avatar) { %>
                <img src="<%= member.avatar %>"
                  alt="De avatar van <%= member.name + ' ' + member.prefix + ' ' + member.surname %>" />
                <% } else { %>
                  <img src="./links/avatar-placeholder.png" alt="placeholder avatar" />
                  <% } %>
                    <h1>
                      <%= member.name + ' ' + member.prefix + ' ' + member.surname %>
                    </h1>
                    <p>nickname: <% if (member.nickname) { %>
                        <%- member.nickname %>
                          <% } %>
                    </p>
            </div>
            <div class="card-switch">
              <div class="content">
                <div class="contact-info">
                  <h2>Contact</h2>
                  <% if (member.gitHubHandle) { %>
                    <a href="<%= member.gitHubHandle %>">Github</a>
                    <% } %>
                      <% if (member.gitHubHandle) { %>
                        <a href="<%= member.website %>">website</a>
                        <% } %>
                </div>
                <hr>
                <h2>Bio</h2>
                <p>
                  <% if (member.bio) { %>
                    <%- member.bio.html %>
                      <% } else { %>
                        This person does not have a bio ;(
                        <% } %>
                </p>
              </div>
            </div>
            <button class="close" value="cancel">sluiten</button>
          </div>
        </dialog>
```

## active nav links
Ik wilde de andere squads ook inladen zodat we er allemaal op staan. Ieder squad zijn eigen pagina. Hier bij heefd cid mij geholpen om te kunnen switchen tussen de drie klassen. Daarna ben ik begonnen met het kijken of ik een active nav kan maken. Na veel mislukte kansen ben ik opnieuwe naar cid gegaan om hulp te vragen. Cid vond het ook lastig maar samen zijn we er wel uitgekomen.
```js
  <section class="site-title">
    <section class="title">
      <h1>FDND <span>
          <%= squad.name %>
        </span> landings pagina</h1>
    </section>
    <section class="filter">
      <p>Kies je squad</p>
      <ul>
        <li><a href="/?squad=squad-a-2022" <% if(squad.slug=="squad-a-2022" ) {%> class="active"<%}%> >Squad A</a></li>
        <li><a href="/?squad=squad-b-2022" <% if(squad.slug=="squad-b-2022" ) {%> class="active"<%}%> >Squad B</a></li>
        <li><a href="/?squad=squat-c-2022" <% if(squad.slug=="squat-c-2022" ) {%> class="active"<%}%> >Squad C</a></li>
      </ul>
    </section>
  </section>
```

## Broertjes hulp/werk
Ik heb niet de tijd om te kijken of ik physics in mijn website kan zeten, omdat ik nu verder moet werken aan iemand anders zijn website. Ik wind het jammer dat ik niet mijn website af kom hebben zoals ik het wilde zo ik ben voor hulp naar mijn broertje ([Calvin](https://github.com/Calvin-Davidson)) gegaan. Hij heeft binnen een uur de physics geschreven om mijn ontwerp compleet te maken. De code hieronder is van hem, ik heb geprobeerd te begrijpen wat hij allemaal doet maar het is nog een stap te veel voor mij. Ik hoop zoiets zelf in de toekomst ook te kunnen maken.
```js
const allTriggers = document.querySelectorAll('.card-trigger')
const startingVelocity = 2.5;
allTriggers.forEach((trigger) => {
    console.log(trigger)

    trigger.velocityX = Math.random() > .5 ? startingVelocity : -startingVelocity;
    trigger.velocityY = Math.random() > .5 ? startingVelocity : -startingVelocity;

    trigger.style.top = (Math.random() * document.getElementsByClassName("squad")[0].offsetHeight)/1.5 + 'px'
    trigger.style.left = (Math.random() * document.getElementsByClassName("squad")[0].offsetWidth)/1.5 + 'px'

    trigger.addEventListener('click', () => {
        const dataId = trigger.dataset.id
        const card = document.getElementById(dataId)
        // card.classList.add('active')
        card.showModal();

        const close_buttons = document.querySelectorAll(".close");
        close_buttons.forEach((close) => {
            close.addEventListener("click", () => {
                card.close()
            });
        })
    })
})


function Tick() {
    allTriggers.forEach(trigger => {
        let currentX = parseFloat(trigger.style.left);
        let currentY = parseFloat(trigger.style.top);

        currentX += trigger.velocityX;
        currentY += trigger.velocityY;

        trigger.style.left = currentX + "px";
        trigger.style.top = currentY + "px";

        CheckCircleWallCollision(trigger, currentX, currentY, trigger.offsetWidth / 2);

        for (let trigger2 of allTriggers) {
            if (trigger === trigger2) continue; // should not check collision on itself

            if (CheckCircleCollision(trigger, trigger2)) {
                ResolveCircleCollision(trigger, trigger2);
            }
        }
    });
    requestAnimationFrame(Tick);
}

function CheckCircleWallCollision(trigger, posX, posY, radius) {
    posX += radius;
    posY += radius;
    if (posX - radius <= 0) {
        trigger.velocityX = Math.abs(trigger.velocityX);
    }
    if (posX + radius >= document.getElementsByClassName("squad")[0].offsetWidth) {
        trigger.velocityX = -Math.abs(trigger.velocityX);
    }
    if (posY - radius <= 0) {
        trigger.velocityY = Math.abs(trigger.velocityY);
    }
    if (posY + radius >= document.getElementsByClassName("squad")[0].offsetHeight) {
        trigger.velocityY = -Math.abs(trigger.velocityY);
    }
}

function CheckCircleCollision(triggerOne, triggerTwo) {
    let circleOneX = parseFloat(triggerOne.style.left);
    let circleOneY = parseFloat(triggerOne.style.top);

    let circleTwoX = parseFloat(triggerTwo.style.left);
    let circleTwoY = parseFloat(triggerTwo.style.top);

    let radiusOne = triggerOne.offsetWidth / 2;
    let radiusTwo = triggerTwo.offsetWidth / 2;

    let pos1 = circleOneX - circleTwoX;
    let pos2 = circleOneY - circleTwoY;

    let dist = Math.sqrt(pos1 * pos1 + pos2 * pos2);

    return (dist < radiusOne + radiusTwo);
}

function ResolveCircleCollision(circle1, circle2) {
    function rotate(velocityX, velocityY, angle) {
        return {
            x: velocityX * Math.cos(angle) - velocityY * Math.sin(angle),
            y: velocityX * Math.sin(angle) + velocityY * Math.cos(angle)
        };
    }


    const xVelocityDiff = circle1.velocityX - circle2.velocityX;
    const yVelocityDiff = circle1.velocityY - circle2.velocityY;

    const xDist =  parseFloat(circle2.style.left) -  parseFloat(circle1.style.left);
    const yDist =  parseFloat(circle2.style.top) -  parseFloat(circle1.style.top);

    // Prevent accidental overlap of circle1s
    if (xVelocityDiff * xDist + yVelocityDiff * yDist >= 0) {

        // Verkrijg de hoek tussen de 2 circles.
        const angle = -Math.atan2(parseFloat(circle2.style.top) - parseFloat(circle1.style.top), parseFloat(circle2.style.left) - parseFloat(circle1.style.left));

        // Rotate beide circles met de angle tussen ze.
        const u1 = rotate(circle1.velocityX, circle1.velocityY, angle);
        const u2 = rotate(circle2.velocityX, circle2.velocityY, angle);

        // Flip de 2 velocities.
        const v1 = {x: u2.x, y: u1.y};
        const v2 = {x: u1.x, y: u2.y};

        // Rotate de velocities terug.
        const vFinal1 = rotate(v1.x, v1.y, -angle);
        const vFinal2 = rotate(v2.x, v1.y, -angle);

        // Apply velocities
        circle1.velocityX = vFinal1.x;
        circle1.velocityY = vFinal1.y;

        circle2.velocityX = vFinal2.x;
        circle2.velocityY = vFinal2.y;
    }
}

Tick();
```