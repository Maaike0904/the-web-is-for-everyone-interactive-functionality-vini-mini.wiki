Ik heb eerst een [YouTube](Link naar de tutorial) video gekeken over ...
<br>Lees [hier](https://github.com/Maaike0904/we-love-web/wiki/Youtube-tutorial-%F0%9F%A4%9F%F0%9F%8F%BC) wat ik daarvan heb geleerd.

Maandag heb ik de codes van Justus geïmplementeerd en samengevoegd met mijn eigen codes. Hierdoor kreeg ik de volgende error:
<img width="1056" alt="Scherm­afbeelding 2023-03-22 om 10 57 37" src="https://user-images.githubusercontent.com/112861144/226869167-a0d47c1f-41d0-4b20-9c9c-a0679ee6c883.png">

Ik kreeg alle bestanden niet op orde omdat ik teveel moest verdanderen. Hierdoor verloor ik het overzicht. Ik heb het voor de maandag gelaten en gewacht tot ik woensdag op school hulp kon vragen.
Ik heb na de les van Suus voor mezelf de keuze gemaakt om alles weer opnieuw op te zetten, en eerst te beginnen met het invulformulier goed op te zetten met html.

In mijn index.js - serverside heb ik eerst alle app naar server omgeschreven:
https://github.com/Maaike0904/the-web-is-for-everyone-interactive-functionality/blob/1ae0b8a2d5b381058fb9ee6fdd3501901a8b1df4/index.js#L10

De port heb ik op 4000 gezet, omdat ik op 8000 mijn vorige sprint heb gezet (server-side-rendering)
https://github.com/Maaike0904/the-web-is-for-everyone-interactive-functionality/blob/1ae0b8a2d5b381058fb9ee6fdd3501901a8b1df4/index.js#L39

***

## Comment section

In het dagboek gedeelte kun je zelf een notitie plaatsen met wat je is opgevallen, op welke dag dat was, en je kunt nog een foto toevoegen van bijvoorbeeld een allergische reactie. Bekijk [hier](https://github.com/Maaike0904/the-web-is-for-everyone-interactive-functionality-vini-mini/blob/1ac142c9e7643416d3edd534dfb463eebd6c9f12/views/index.ejs#L88-L111) mijn code. Ik wilde eerst geen fieldset gebruiken, omdat het maar een klein formulier is. Tijdens het bouwen kwam ik erachter dat het misschien toch wel handig is om de invoervelden onder elkaar te krijgen. Alles staat binnen een form en is opgebouwd uit een fieldset, label en een input(-type). 

Zo ziet de interface eruit:
<br><img width="413" alt="Scherm­afbeelding 2023-03-27 om 11 42 06" src="https://user-images.githubusercontent.com/112861144/227904874-8c769c18-e87d-4a00-adbf-68652e4ff92c.png">

***

Nadat ik mijn comment-section klaar had gemaakt voor het plaatsen van een comment (interface), kreeg ik het volgende probleem:
<img width="1440" alt="Scherm­afbeelding 2023-03-24 om 11 28 09" src="https://user-images.githubusercontent.com/112861144/227902229-fb8c7ad6-c142-4b82-a24e-5185ba6e9b67.png">
<br> Alles kwam onder elkaar te staan in plaats van naast elkaar.
Uiteindelijk heb ik gevonden dat het door mijn [<main>](https://github.com/Maaike0904/the-web-is-for-everyone-interactive-functionality-vini-mini/blob/1ac142c9e7643416d3edd534dfb463eebd6c9f12/views/partials/head.ejs#L33) tag kwam. Deze was verdwenen. Op deze main tag had ik display flex gezet, dus zonder deze main komt het inderdaad onder elkaar te staan. Ik heb dit ontdekt doordat ik mijn oude versie ging vergelijken met mijn huidige versie. 

