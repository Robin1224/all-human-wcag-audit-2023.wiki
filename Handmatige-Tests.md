# Handmatige Tests

## Keyboard navigatie

Eerst heb ik de navigatie getest met een toetsenbord. Veel mensen kunnen niet of niet goed een muis gebruiken, en hebben daarom alleen de optie om met een toetsenbord te navigeren. Het is daarom belangrijk dat gebruikers met een toetsenbord alles op de website kunnen bereiken en bedienen.

Op de website van O'Reilly, zijn alle interactieve elementen focusbaar met de TAB toets. De volgorde van de focus is logisch en werkt goed. Echter zijn de focus states op bepaalde elementen niet voldoende. Er zijn een aantal elementen, waaronder bijvoorbeeld de tabs (pun not intended) bovenin een van de secties.

![image](https://github.com/Robin1224/nextjs-crossmarx-accessible-website/assets/81151231/f3335d54-f2fa-4673-825e-4a73ebde65c4)
> Op deze foto bijvoorbeeld is het onduidelijk dat de eerste tab niet alleen actief is, maar dat ook de focus state op dit element zit. Dit zou verholpen kunnen worden door een betere focus state toe te passen op dit element, die niet overgeschreven wordt door de active state.

&nbsp;

## Screenreader

Vervolgens heb ik getest met een screenreader. Het is namelijk belangrijk dat mensen die niet of minder goed kunnen zien, ook de website kunnen navigeren en gebruiken. Hiervoor gebruiken zij een screenreader. Echter moet de website daar wel rekening mee houden, wat ik dus hier heb getest.

Over het algemeen is de pagina naar mijn ervaring goed te navigeren met een screenreader. Alle knoppen en links zijn gelabeld, en geven aan wat hun functie is. Echter zijn er twee verbeterpunten die ik tegenkwam:

&nbsp;

![image](https://github.com/Robin1224/nextjs-crossmarx-accessible-website/assets/81151231/e1703b6e-2a66-4d2d-b4ed-54bb9e1cf5c6)
> Bij een sectie met cursussen, worden alle cursusnamen twee keer voorgelezen. Zij worden eerst voorgelezen, vervolgens leest de screenreader de rest van de informatie over de cursus, en ten slotte wordt de cursusnaam weer herhaald. Dit vond ik persoonlijk nogal verwarrend en onnodig.

&nbsp;

![image](https://github.com/Robin1224/nextjs-crossmarx-accessible-website/assets/81151231/9785bdab-a5b0-428e-b523-224cfaa16976)
> Bij een sectie over recent toegevoegde boeken, staat er een korte beschrijving van het boek bij iedere card. Deze beschrijving is relatief kort, en geeft een breed idee van waar het boek over gaat. Echter, wanneer dit element door een screenreader gelezen wordt, is het al snel duidelijk dat de tekst een stuk langer is dan het lijkt. Er is hier veel tekst die dus niet visueel zichtbaar is, maar wat de screenreader wel 
leest. Dit zorgt ervoor dat de screenreader een soort van vast komt te zitten bij dit stuk tekst, en hier heel lang doorleest, terwijl het eigenlijk maar als een korte beschrijving bedoeld is.

## Interactive elements

