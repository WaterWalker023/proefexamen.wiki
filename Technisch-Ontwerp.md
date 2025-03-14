# AI Adventure PenPaws
In dit document zal ik onze scripts verwerken van dit project, hierin leg ik uit hoe ze werken & hoe wij bepaalde oplossingen voor deze scripts hebben gedaan.

## Bor C# script's

### MainMenu C# script
Wanneer je op start klikt in main menu gaat de camera naar de gameplay camera positie & verdwijnt de muis. Wanneer de camera de positie heeft bereikt word er een unity event gebruikt om de movement van de player te activeren. Er word ook een unity event gebruikt wanneer je op start klikt, voor UI elementen, de cursor uitzetten & de movement uitzetten totdat je de positie heeft bereikt.

![StartMenu](https://github.com/user-attachments/assets/436289d8-5869-45d1-ad8b-5ddcd33a6483)

### PauseMenu C# script
Wanneer je op "Escape" drukt, word de game gepauzeerd. Time.timescale word op 0 gezet waardoor alles op pauze staat. Er word een unity event gebruikt om meerdere UI elementen weer aan te zetten & de cursor word weer zichtbaar gemaakt zodat je op escape of main menu kan klikken. Gaat allemaal weer uit als "Escape" nog een keer indrukt of op resume button klikt. Hierdoor zal de time.timescale weer op 1 staan waardoor de game verder gaat, ook zal de meerdere UI elementen weer weggaan & de cursor word weer onzichtbaar.

![PauseMenu](https://github.com/user-attachments/assets/a0e74a00-993c-489c-b0de-f3ba2fee4a4b)

### Timer C# script
Wanneer de camera op de gameplay camera positie zit begint de timer met aftellen. Hierdoor kan je checken hoeveel tijd je hebt om je pen pal te vinden.

![TimerImproved](https://github.com/user-attachments/assets/7b60ba4b-ac46-4769-a5ba-84919fc71760)

### NPC Movement C# Script
Terwijl jij op de map rondloopt, lopen er ook NPC's rond. Ze lopen rond met behulp van een NavMesh, hiermee kunnen ze zien waar ze overal kunnen lopen. Ik gebruik ook een waypoint system voor de NPC, telkens als ze net voor hun eindbestemming van een waypoint komen te staan pakken ze een nieuwe waypoint uit en lopen zij daarheen. Dit gaat dan telkens zo door tot het einde van de game.

![NPCMovementFinalized](https://github.com/user-attachments/assets/1bc56556-4521-4ac4-8458-501d169cb8d1)

## Tom C# scripts

## Mauro C# scripts