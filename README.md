# Causette voor Mac

Zet je cursor in een tekstveld en druk op **⌥ Spatie**. Spreek je tekst in en druk nog eens om hem in te voegen. Met **Esc** of het kruisje annuleer je.

[Download Causette voor Mac](https://github.com/daanvanhasselt/causette-releases/releases/latest) · [Bekijk de Engelse videolessen](https://daanvanhasselt.github.io/causette-releases/)

Via **Help → Videolessen** in het menubalkmenu open je het overzicht en zeven Engelstalige lessen. In een venster van Causette werkt ook **⌘?**. Je kunt zonder internet zoeken, een zin aanklikken om erheen te springen en de ondertiteling aanzetten.

## Aan de slag

Causette volgt standaard de primaire taal en de weergave van je Mac. Bij een andere taal dan Nederlands gebruikt Causette Engels. Kies **Instellingen… → Algemeen** (Settings… → General) om de app-taal of weergave te wijzigen. Je keuze blijft bewaard. **Gesproken taal** bepaalt apart in welke taal je dicteert.

1. Pak het zipbestand uit en sleep Causette naar **Programma’s**. Je hebt macOS 15 of nieuwer nodig op een Mac met Apple Silicon of Intel.
2. Open Causette en bewaar je eigen [OpenAI-API-sleutel](https://platform.openai.com/api-keys). Je sleutel gaat in de macOS-sleutelhanger. Het gebruik van de API kost geld.
3. Klik op **Geef toegang…** en schakel Causette in bij **Toegankelijkheid** voor tekstinvoer. Sta bij het eerste dictaat de microfoon toe.
4. Via het golfje in de menubalk kies je een sneltoets, dicteermodel en gesproken taal. Zet bijzondere namen en termen op aparte regels in de woordenlijst.

Met het live model zie je de tekst tijdens het spreken. Het venster groeit mee tot tien regels. Scrol omhoog om terug te lezen en weer helemaal omlaag om je stem te volgen. Klik onder **Transcripts** op een van de drie meest recente teksten om het hele transcript naar het klembord te kopiëren.

Met het live model kun je tijdens het dicteren meteen typen in het zwevende venster. Tijdens het bewerken krijgt Causette de toetsenbordfocus. Klik je in een andere app, dan kun je weer in het dictaat klikken om verder te corrigeren. De cursor volgt de nieuwe tekst zolang hij achteraan staat. Selecteer met **⇧←** een letter of met **⌥⇧←** een woord en typ de correctie. Je kunt ook klikken of met **Backspace** wissen. Nieuwe spraak komt achteraan, ook als je midden in de tekst bezig bent. Met **⌘Z** en **⇧⌘Z** kun je je correcties ongedaan maken en opnieuw uitvoeren.

Druk opnieuw op je sneltoets om de tekst in het oorspronkelijke veld in te voegen. Causette geeft je correcties voorrang bij het verwerken van de definitieve transcriptie. De bibliotheek bewaart dezelfde tekst als je het bewaren hebt ingeschakeld.

In iTerm2 mag de cursor tijdens het dicteren verschuiven door nieuwe uitvoer. Blijf in hetzelfde paneel als je Herdr gebruikt. macOS kan meerdere panelen als één tekstgebied zien. In WhatsApp gebruikt Causette bij voorkeur de plakfunctie van de app.

In ChatGPT Desktop en Claude Desktop kan het bij de eerste keer openen even duren voordat het tekstveld beschikbaar is. Klik in het berichtveld en wacht ongeveer twee seconden voordat je begint te dicteren. Verschijnt de melding toch, klik dan opnieuw in het veld en kies **Voeg in**.

Als invoegen en plakken niet beschikbaar zijn, kan Causette een tekst van één regel voor je typen. Laat de cursor in hetzelfde veld staan. Wissel je tijdens het typen van veld, dan stopt Causette en kun je met de melding verdergaan waar je was gebleven.

Kan Causette je dictaat niet invoegen? In de melding kies je **Kopieer** voor de tekst die nog niet is verstuurd, of je klikt eerst in het gewenste tekstveld en kiest **Voeg in**. Met het kruisje sluit je de melding zonder iets te kopiëren of in te voegen. Doe je niets, dan verdwijnt de melding na 15 seconden. Zolang de muisaanwijzer erop staat, blijft ze zichtbaar.

## Transcripts terugvinden

[Bekijk les 4 over de bibliotheek](https://daanvanhasselt.github.io/causette-releases/#les-04)

Onder **Transcripts** staan de eerste woorden van maximaal drie recente transcripts. Klik op een van die regels om de volledige tekst naar het klembord te kopiëren. Een korte melding bevestigt dat de tekst is gekopieerd. Kies **Alle transcripts…** om de bibliotheek te openen. Onder **Transcripties** staan dictaten en audiobestanden. Onder **Vergaderingen** staan de opgenomen gesprekken. Elk tabblad onthoudt de zoekterm en de selectie zolang het venster open is. Zoek met **⌘F** in de volledige tekst, filter op bron en blader met de pijltjestoetsen. Met **⇧⌘C** kopieer je het hele transcript en met **⌘S** bewaar je een tekstbestand. Dubbelklik op een transcript om een kopie te bewerken. Via de prullenmand verwijder je na bevestiging het geselecteerde transcript.

Causette bewaart standaard de definitieve tekst, bron en datum van dictaten, vergaderingen en uitgeschreven bestanden op deze Mac, zonder aantal- of tijdslimiet. De database in `~/Library/Application Support/Causette/` bevat alleen de verwijzing naar eventueel apart bewaarde vergaderaudio. Met **⌘Z** herstel je een verwijderd transcript zolang het bibliotheekvenster open is. Bewerkingen in een resultaatvenster veranderen het origineel in de bibliotheek niet.

Klik bij een vergadering met sprekerlabels op een naam om alleen de bijdragen van die spreker te lezen. Bij nieuwe vergaderingen met bewaarde audio kun je de opname afspelen en via een tijdcode naar een spreekbeurt springen. De tekst volgt de opname. Het sprekerfilter verandert alleen de weergave. Bij kopiëren en exporteren blijft het volledige transcript behouden.

Zet **Instellingen… → Bewaar transcripts op deze Mac** uit om nieuwe teksten buiten de bibliotheek te houden. Het laatste resultaat blijft dan alleen in het geheugen beschikbaar tot het volgende transcript of het afsluiten van Causette. Bestaande transcripts blijven in de bibliotheek.

## OpenAI-gebruik en kosten

[Bekijk les 5 over gebruik en kosten](https://daanvanhasselt.github.io/causette-releases/#les-05)

Open **Instellingen… → Algemeen → Gebruik en kosten…** (Engels **Settings… → General → Usage & Costs…**). Kies een periode, activiteit, model en status. Klik op een balk of regel om de onderliggende aanvragen te bekijken. Onder **Opdrachten** zie je alle delen en herhaalde pogingen van dezelfde opname binnen je selectie. Klik op een aanvraag voor aantallen, tarieven en kosten per onderdeel.

**Specificatie** toont welk deel van het subtotaal is berekend uit door OpenAI gemeld verbruik en welk deel is geschat op basis van lokaal gemeten audioduur. De prijs per minuut geldt voor [live dicteren](https://developers.openai.com/api/docs/models/gpt-live-transcribe) en [gewone transcriptie](https://developers.openai.com/api/docs/models/gpt-transcribe). Bij [sprekerherkenning](https://developers.openai.com/api/docs/models/gpt-4o-transcribe-diarize) tellen audio-invoer, tekstinvoer en tekstuitvoer apart mee. Tokens ontbreken bij sommige modellen. Een streepje betekent dat een waarde onbekend is. De audioduur telt alle pogingen mee. Aanvragen zonder berekenbare prijs blijven buiten het subtotaal.

**Exporteer** bewaart de huidige selectie als CSV met losse aanvragen of groepscijfers, of als JSON met beide. CSV gebruikt UTC-tijdstippen en een punt als decimaalteken. De periodekeuze volgt de lokale kalender.

De registratie begint bij de eerste aanvraag vanaf versie 0.1.4 op deze Mac. Het kostenlog blijft lokaal bewaard tot je het verwijdert. Causette synchroniseert het log niet. Causette bewaart gebruiksgegevens lokaal, ook als je geen transcripts bewaart. Het log bevat geen opnames, tekst, bestandsnamen of sleutels. De bedragen zijn gebaseerd op de standaardtarieven in USD bij de aanvraag. Voor gefactureerde kosten, kortingen en ander accountgebruik raadpleeg je het [OpenAI-dashboard](https://platform.openai.com/usage).

## Sneltoetsen en versiegeschiedenis

[Bekijk les 6 over sneltoetsen](https://daanvanhasselt.github.io/causette-releases/#les-06)

Open **Instellingen… → Sneltoetsen**, klik op de combinatie en druk de nieuwe toetsen tegelijk in. **Esc** annuleert. Het kruisje wist een sneltoets en de ronde pijl herstelt de standaard. Alleen **Start en stop** werkt ook buiten Causette. Is de combinatie bezet, dan blijft je eerdere keuze behouden.

In **Over Causette** vind je het versienummer, de build en de volledige versiegeschiedenis. Deze informatie is ook offline beschikbaar.

## Privacy en hulp

[Bekijk les 7 over diagnostiek en hulp](https://daanvanhasselt.github.io/causette-releases/#les-07)

Causette registreert starten, technische fouten en herstel lokaal in het macOS-systeemlog. **Instellingen → Privacy en hulp → Deel diagnostiek** staat standaard uit. Als je het aanzet, krijgt Coulisse crashrapporten, versies, prestatiemetingen en vaste meldingen over functiegebruik en fouten. De app gebruikt een willekeurige sessiecode zonder blijvend installatie- of gebruikersnummer. Audio, transcripts, bestandsnamen en API-sleutels blijven buiten deze metingen.

- **Geef feedback** verstuurt je categorie en tekst zonder schermafbeelding of sessiecode. Laat persoonsgegevens en sleutels weg.
- **Bekijk diagnostisch rapport** toont de macOS-versie, de build en recente technische meldingen. Pas na **Verstuur rapport** krijg je een code die je binnen tien minuten aan de helpdesk kunt geven.
- **Vraag hulpcode aan** geeft een code voor vijf minuten. Kies per sessie voor alleen diagnostiek of laat de helpdesk maximaal een uur meekijken met de bediening, muis en klikken. Je opnamen en transcripties blijven privé. Kies **Stop** of sluit Instellingen om dit te beëindigen.

Zonder verbinding wacht de verzending van metingen en feedback. Zet delen uit om de live hulp te stoppen en de lokale wachtrij te wissen. Al ontvangen gegevens blijven bij Coulisse. Wil je het delen daarna weer aanzetten, sluit Causette dan af en open de app opnieuw.

## Automatisch starten

Klik op het golfje in de menubalk en kies **Instellingen… → Start bij inloggen**. De optie staat standaard uit. Als macOS om toestemming vraagt, klik dan op **Sta toe in Systeeminstellingen…** en schakel Causette in bij de inlogonderdelen.

Na het inloggen staat Causette klaar in de menubalk. Je start zelf de opname. Zet de schakelaar weer uit om Causette voortaan handmatig te openen.

## Bestanden en vergaderingen

Kies **Schrijf audiobestand uit** of **Neem vergadering op** in het menu. Je kunt sprekers laten onderscheiden, de tekst bewerken, kopiëren en bewaren. Bij lange opnames kan dezelfde spreker per deel een andere letter krijgen. De woordenlijst werkt alleen zonder sprekerlabels.

Vraag vooraf toestemming aan de deelnemers. Causette neemt je microfoon en het geluid van je Mac op, ook uit andere apps. Geef hiervoor toegang bij **Scherm- en systeemaudio-opname**. Causette bewaart geen schermbeelden. Gebruik liefst een koptelefoon tegen echo.

Controleer **Gesproken taal** vóór het starten of bij het openen van een bestand. Deze keuze geldt voor die ene opname en staat los van de interfacetaal. De twee meters tonen geluid dat van de microfoon en de Mac naar schijf is geschreven. Een stille systeemmeter is normaal bij een gesprek in dezelfde ruimte. Na vier seconden zonder audiogegevens of acht seconden zonder hoorbaar geluid verschijnt een waarschuwing. Causette mengt de sporen en stuurt ze pas na **Stop** naar OpenAI.

**Bewaar audio op deze Mac tot ik die verwijder** staat bij de eerste vergadering aan. Causette onthoudt de keuze zodra je de opname start. Via **Toon vergaderopnames** in de menubalk vind je de WAV-bestanden per datum in `~/Library/Application Support/Causette/Meeting Audio/`. Je kunt ze opnieuw openen met **Schrijf audiobestand uit…**. Na een onderbreking kunnen er twee aparte WAV-bestanden staan. De app werkt hun kopregels tijdens de opname ongeveer elke seconde bij. Verwijder bewaarde opnames zelf in Finder. Het wissen of uitschakelen van de transcriptgeschiedenis verwijdert geen audio.

Zonder deze optie gebruikt Causette een tijdelijke map. Bewaar dan de audio via het resultaat- of herstelvenster voordat je dit sluit. Bij een crash kunnen tijdelijke bestanden achterblijven. Opnieuw proberen stuurt audio opnieuw en kan extra kosten geven.

Bij een duidelijke introductie zoals ‘Ik ben Vera’ kan Causette de naam lokaal boven alle bijdragen van die spreker in hetzelfde deel zetten. Bij twijfel of dubbele namen blijven de letters staan.

Als je Nederlands hebt gekozen en een deel Engels lijkt, verschijnt een waarschuwing. Bij bruikbare sprekerstijden kun je **Opnieuw in het Nederlands…** kiezen. Pas na bevestiging stuurt Causette de oorspronkelijke audio per spreekbeurt van het betreffende deel naar `gpt-transcribe`. Dit kost extra. De sprekerindeling en tijden blijven behouden. Het resultaat opent naast de eerdere versie. De taalcontrole is een schatting en kan korte of meertalige passages missen.

## Privacy en updates

- Voor transcriptie gaat audio naar OpenAI. Dat gebeurt tijdens het dicteren, bij het uitschrijven van een bestand en na het stoppen van een vergadering. Vergaderaudio blijft standaard lokaal bewaard tot je die zelf verwijdert. Je kunt dit vóór het opnemen uitzetten.
- In sommige editors gebruikt Causette het klembord om tekst in te voegen. Beveiligde velden worden overgeslagen.
- In de instellingen kun je automatische updatecontroles uitschakelen. Je kiest zelf wanneer je een update installeert.

## Sessie delen

Na het inschakelen van diagnostiek kun je onder **Instellingen → Privacy en hulp** kiezen voor **Deel sessie tot afsluiten**. Deze aparte optie staat standaard uit. Je deelt een vereenvoudigde weergave van ondersteunde vensters, muisbewegingen en klikken. Je audio en transcripties blijven privé. Je kunt het delen op elk moment stoppen. Opnames van gedeelde hulpsessies worden maximaal 30 dagen bewaard. De beheerder moet sessies delen ook toestaan.
