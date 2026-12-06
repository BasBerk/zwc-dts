# Zo werkt de website van ZWC DTS

## In het kort

De website zwc-dts.nl bestaat uit gewone tekstbestanden die op GitHub staan. Wie een tekst aanpast en die wijziging goedkeurt, ziet hem een paar minuten later vanzelf op de site. Er is geen inlogscherm of beheerpagina zoals bij WordPress: GitHub is het beheerpaneel.

De keten werkt zo:

1. Je past een tekst aan of voegt een foto toe, meestal gewoon in je browser op github.com.
2. GitHub bewaart die wijziging, met je naam en een korte omschrijving erbij.
3. Iemand keurt de wijziging goed (dat kan jijzelf zijn).
4. Een programma genaamd Hugo maakt van alle teksten een complete website.
5. GitHub zet die website online op zwc-dts.nl. Dit duurt ongeveer 1 minuut.

```mermaid
flowchart LR
    A["<b>Jij</b><br/>past tekst of foto aan<br/>op github.com"] --> B["<b>Branch</b><br/>veilige kopie,<br/>nog niet online"]
    B --> C["<b>Pull request</b><br/>meekijken,<br/>dan mergen"]
    C --> D["<b>Hugo</b><br/>bouwt de site<br/>automatisch, ±1 min"]
    D --> E["<b>zwc-dts.nl</b><br/>wijziging staat online"]
    style C stroke-width:3px
```

Je hoeft dus niets te installeren om teksten te wijzigen. Alleen een GitHub-account en toegang tot de repository (de map met alle bestanden van de site).

## Begrippen in gewone taal

Je komt een handvol Engelse woorden tegen. Dit is wat ze betekenen.

| Woord | Wat het is | Vergelijking |
| --- | --- | --- |
| Git | Een programma dat elke wijziging aan bestanden bijhoudt: wie, wat en wanneer. Elke oude versie blijft terug te halen. | "Versiegeschiedenis" in Word of Google Docs, maar dan voor een hele map. |
| GitHub | De website (github.com) waar onze bestanden met Git worden bewaard. Hier pas je teksten aan en keur je wijzigingen goed. | Een gedeelde Google Drive-map met ingebouwde versiegeschiedenis. |
| Repository (repo) | De map op GitHub met alle bestanden van de website. Die van ons heet BasBerk/zwc-dts. | De projectmap. |
| Commit | Eén opgeslagen wijziging, met een korte omschrijving zoals "Uitslag Ronde van Assendelft toegevoegd". | Op "Opslaan" drukken, met een notitie erbij. |
| Branch | Een eigen kopie van de site waarin je veilig kunt werken zonder de echte site te raken. De echte site heet `master`. | Een conceptversie naast het origineel. |
| Pull request (PR) | Een verzoek om je wijzigingen uit een branch over te nemen in de echte site. Anderen kunnen meekijken en reageren. | "Wil je dit even nakijken voor het online gaat?" |
| Merge | Het goedkeuren en samenvoegen van een pull request. Daarna gaat de wijziging live. | Het concept definitief maken. |
| Hugo | Het programma dat van de losse tekstbestanden een complete website bouwt, met menu, opmaak en sponsors. | Een drukkerij: jij levert de tekst, Hugo maakt het boekje. |
| Markdown | De eenvoudige schrijfwijze van onze tekstbestanden. Met een paar tekens maak je kopjes, vet en lijstjes. | Opmaak met leestekens in plaats van knoppen. |
| GitHub Actions | Het automatische stappenplan dat na elke merge Hugo laat bouwen en de site online zet. | De bezorger die het boekje rondbrengt. |

## Stap 1: een GitHub-account aanmaken

Een account is gratis en duurt ongeveer 5 minuten.

1. Ga naar [github.com/signup](https://github.com/signup).
2. Vul je e-mailadres in. Gebruik een adres dat je echt leest, want GitHub stuurt er een code naartoe.
3. Kies een wachtwoord. Kies bij voorkeur een lang wachtwoord en bewaar het in een wachtwoordmanager.
4. Kies een gebruikersnaam, bijvoorbeeld `voornaam-achternaam`. Deze is zichtbaar voor anderen.
5. Los de korte puzzel op die controleert of je een mens bent.
6. Vul de code in die je per e-mail ontvangt.
7. Kies het gratis plan ("Free"). Vragen over je werk of team mag je overslaan.

### Tweestapsverificatie

GitHub vraagt je binnen enkele weken om tweestapsverificatie aan te zetten. Dat betekent dat je bij het inloggen naast je wachtwoord ook een code invult van een app op je telefoon. Gebruik daarvoor bijvoorbeeld Google Authenticator of Microsoft Authenticator. Bewaar de herstelcodes die GitHub je geeft op een veilige plek.

### Toegang tot de website krijgen

Met een nieuw account kun je de bestanden van de site wel bekijken, maar nog niet wijzigen.

1. Stuur je GitHub-gebruikersnaam naar de beheerder van de website.
2. De beheerder nodigt je uit voor de repository BasBerk/zwc-dts.
3. Je krijgt een e-mail van GitHub. Klik op "View invitation" en daarna op "Accept invitation".

Daarna kun je meteen aan de slag. De repository vind je op [github.com/BasBerk/zwc-dts](https://github.com/BasBerk/zwc-dts). Zet hem bij je bladwijzers.

## Waar staat wat

Voor bijna al het werk heb je maar drie plekken nodig: `content` voor teksten, `static/images` voor foto's en `hugo.yaml` voor het menu.

| Map of bestand | Wat staat erin | Voorbeeld |
| --- | --- | --- |
| `content/nieuws/` | Nieuwsberichten, één bestand per bericht | `content/nieuws/instapkoers.md` |
| `content/categorie/` | Pagina's per categorie renners | `content/categorie/jeugd.md` |
| `content/wedstrijden/` | Pagina's van onze wedstrijden | `content/wedstrijden/vuurlinie.md` |
| `content/` (losse bestanden) | Overige pagina's | `content/lid-worden.md`, `content/wpga.md` |
| `static/images/news/` | Foto's bij nieuwsberichten, een map per onderwerp | `static/images/news/koersklas/` |
| `static/images/logos/` | Logo's van sponsors en adverteerders | `static/images/logos/clients/` |
| `hugo.yaml` | Menu bovenaan, links onderaan, sponsorlogo's | De regel `- title: KOERS•KLAS` |
| `content/_to_delete/` | Oude pagina's die niet meer gebruikt worden | Niet aanpassen |

De bestandsnaam bepaalt het webadres. Het bestand `content/wpga.md` wordt de pagina zwc-dts.nl/wpga. Gebruik daarom kleine letters en streepjes in plaats van spaties.

Mappen als `layouts` en `themes` bepalen de vormgeving. Die hoef je voor gewone teksten nooit aan te raken.

## Markdown schrijven

Elke pagina is een tekstbestand dat eindigt op `.md`. Het bestaat uit twee delen: bovenaan de instellingen tussen twee regels `---`, daaronder de tekst.

### De instellingen bovenaan (frontmatter)

Dit stukje vertelt Hugo hoe de pagina heet en hoe hij eruit moet zien. Voor een gewone pagina:

```markdown
---
title: Wielerploeg Groot Amsterdam
sidebar: True
sidebarlogo: logo
include_footer: True
---
```

Voor een nieuwsbericht:

```markdown
---
title: "Mooie overwinning in Assendelft"
date: 2026-12-06
layout: nieuws
sidebar: false
include_footer: True
image: "/images/news/assendelft-2026/podium.jpg"
---
```

De `date` bepaalt de volgorde op de nieuwspagina. De `image` is de grote foto bovenaan het bericht en in het overzicht.

### De tekst

| Je typt | Je ziet op de site |
| --- | --- |
| `## Trainingstijden` | Een kopje |
| `### Zomer` | Een kleiner kopje |
| `**belangrijk**` | **belangrijk** (vet) |
| `*schuin*` | *schuin* (cursief) |
| `- eerste punt` | Een opsommingsteken |
| `1. eerste stap` | Een genummerde lijst |
| `[naar wpga.nl](https://wpga.nl)` | Een link met de tekst "naar wpga.nl" |
| Een lege regel | Een nieuwe alinea |

### Regels voor onze site

- **Gebruik nooit een kopje met één `#`.** De paginatitel komt al uit `title:` bovenaan. Begin kopjes in de tekst altijd met `##`.
- **Foto's in een nieuwsbericht** plaats je zo, met een korte beschrijving voor slechtzienden:

```markdown
{{< newsimage src="/images/news/assendelft-2026/sprint.jpg" alt="Sprint op de Dorpsstraat" caption="De sprint om de overwinning" >}}
```

- **Links naar een andere pagina van onze eigen site** schrijf je zo. Als de pagina niet bestaat, weigert Hugo de site te bouwen, zodat er nooit een kapotte link online komt:

```markdown
[KOERS•KLAS]({{< ref "koersklas.md" >}})
```

- **Knoppen** onderaan een pagina kopieer je het makkelijkst van een bestaande pagina, bijvoorbeeld `content/jeugdverzet.md`.

## Een pagina wijzigen via de GitHub-website

Dit is de manier voor 90% van het werk: een tikfout verbeteren, een datum aanpassen of een alinea toevoegen. Alles gebeurt in je browser.

### Bewerken

1. Ga naar [github.com/BasBerk/zwc-dts](https://github.com/BasBerk/zwc-dts) en log in.
2. Klik op de map `content` en zoek het bestand van de pagina. Weet je niet welk bestand het is? Kijk naar het webadres: zwc-dts.nl/trainingen staat in `content/trainingen.md`.
3. Klik op het bestand en daarna rechtsboven op het potloodje ("Edit this file").
4. Pas de tekst aan. Met het tabblad "Preview" zie je ongeveer hoe het eruit komt te zien.

### Opslaan als voorstel

5. Klik rechtsboven op de groene knop "Commit changes...".
6. Schrijf bij "Commit message" in een paar woorden wat je hebt gedaan, bijvoorbeeld "Trainingstijden winter aangepast".
7. Kies **"Create a new branch for this commit and start a pull request"**. Zo komt je wijziging niet direct online en kan het eerst gecontroleerd worden.
8. Klik op "Propose changes".

### Pull request openen

9. Je ziet nu een pagina "Open a pull request". Schrijf eventueel een korte toelichting.
10. Klik op "Create pull request".
11. GitHub voert een korte beveiligingscheck uit (GitGuardian). Na een paar seconden zie je een groen vinkje. Let op: de site zelf wordt pas na de merge gebouwd, dus controleer je tekst goed met "Files changed".

### Goedkeuren en live zetten

12. Laat iemand anders meekijken als je twijfelt. Die kan reageren in het pull request.
13. Is alles goed? Klik op "Merge pull request" en daarna op "Confirm merge".
14. Klik eventueel op "Delete branch" om de kopie op te ruimen. Je wijziging is nu veilig opgeslagen in `master`.

Na de merge staat je wijziging binnen een paar minuten op zwc-dts.nl.

> **Mag het ook direct?** Bij stap 7 kun je ook "Commit directly to the master branch" kiezen. Dan gaat de wijziging meteen live, zonder controle. Doe dat alleen bij een kleine tikfout waar je zeker van bent.

## Een nieuwsbericht of nieuwe pagina toevoegen

Eerst upload je de foto's, daarna maak je het tekstbestand aan. In die volgorde, want de tekst verwijst naar de foto's.

### Foto's uploaden

1. Ga in de repository naar `static/images/news/`.
2. Klik op "Add file" en dan "Upload files".
3. Wil je een nieuwe map, bijvoorbeeld `assendelft-2026`? Sleep dan je foto's erin en zet bovenaan in het padveld de mapnaam erbij: `static/images/news/assendelft-2026/`. Je kunt ook eerst de map openen als die al bestaat.
4. Gebruik bestandsnamen zonder spaties, bijvoorbeeld `podium.jpg`.
5. Maak foto's vooraf kleiner, liefst onder 1 MB per foto. Telefoonfoto's van 5 MB maken de site traag.
6. Kies "Create a new branch" en klik op "Propose changes". Onthoud de naam van de branch.

### Het bericht schrijven

1. Ga naar `content/nieuws/`. Kies linksboven de branch van je foto's, zodat alles in één pull request komt.
2. Klik op "Add file" en dan "Create new file".
3. Geef het bestand een naam als `ronde-van-assendelft-2026.md`.
4. Kopieer de frontmatter van een nieuwsbericht uit het hoofdstuk Markdown, en vul titel, datum en foto in.
5. Schrijf je tekst eronder.
6. Klik op "Commit changes...", kies dezelfde branch en maak daarna het pull request aan zoals hierboven beschreven.

Tip: open een bestaand bericht, bijvoorbeeld `content/nieuws/koersklas.md`, en gebruik het als voorbeeld.

### Een nieuwe pagina in het menu zetten

Een losse pagina, zoals `content/wpga.md`, verschijnt niet vanzelf in het menu. Daarvoor pas je `hugo.yaml` aan.

1. Open `hugo.yaml` en klik op het potloodje.
2. Zoek een bestaande menu-regel, bijvoorbeeld:

```yaml
    - title: KOERS•KLAS
      url: /koersklas
```

3. Kopieer die twee regels en zet ze eronder, met jouw titel en webadres.
4. **Let op de spaties aan het begin van elke regel.** In dit bestand betekenen ze iets. Neem exact hetzelfde aantal spaties over als de regel erboven, en gebruik nooit de Tab-toets.
5. Wil je de pagina ook onderaan in de footer? Zoek dan in hetzelfde bestand naar `column1` en voeg daar op dezelfde manier een `- text:` en `link:` toe.

Twijfel je bij `hugo.yaml`? Gebruik dan zeker een pull request en vraag iemand mee te kijken. Een fout in dit bestand kan de hele site tegenhouden.

## Na het mergen: online en controleren

Na een merge bouwt GitHub de site automatisch opnieuw. Dat duurt ongeveer 1 minuut, daarna staat de wijziging op zwc-dts.nl.

### Volgen of het gelukt is

1. Klik in de repository bovenaan op het tabblad **Actions**.
2. Bovenaan staat "Deploy Hugo site to Pages" met de naam van je pull request.
3. Een geel bolletje betekent bezig, een groen vinkje gelukt, een rood kruisje mislukt.
4. Bij een groen vinkje: open zwc-dts.nl en ververs de pagina met Ctrl+F5 (Windows) of Cmd+Shift+R (Mac). Zonder verversen toont je browser soms nog de oude versie.

### Als het misgaat

| Wat zie je | Wat is er waarschijnlijk aan de hand | Wat doe je |
| --- | --- | --- |
| Rood kruisje bij Actions | Hugo kan de site niet bouwen. Vaak een link met `ref` naar een pagina die niet bestaat, of een spatie te veel in `hugo.yaml`. | Klik op het kruisje en lees de rode regel. Herstel het bestand of vraag hulp. De oude site blijft gewoon online staan. |
| Wijziging niet zichtbaar | De browser toont een oude versie, of de bouw is nog bezig. | Wacht 2 minuten en ververs met Ctrl+F5 of Cmd+Shift+R. |
| Foto niet zichtbaar | Het pad klopt niet precies, of er zit een hoofdletter verschil in de naam. | Vergelijk het pad in de tekst letter voor letter met de bestandsnaam. `Foto.JPG` is niet hetzelfde als `foto.jpg`. |
| Pagina ziet er rommelig uit | Een HTML-stukje (bijvoorbeeld van de knoppen) is niet goed afgesloten. | Vergelijk met een pagina die wel goed is en kopieer het blok opnieuw. |

### Een fout terugdraaien

Niets gaat verloren. Elke oude versie blijft bewaard.

1. Ga naar het tabblad **Pull requests** en kies "Closed".
2. Open het pull request dat de fout veroorzaakte.
3. Klik onderaan op **"Revert"**. GitHub maakt een nieuw pull request dat de wijziging ongedaan maakt.
4. Merge dat pull request. Na ongeveer 1 minuut staat de oude versie weer online.

## Voor gevorderden: werken op je eigen computer

Voor grotere klussen, zoals een nieuwe wedstrijdpagina of het aanpassen van de vormgeving, is werken op je eigen computer prettiger. Dan zie je het resultaat direct, nog voordat iets online staat. Voor gewone tekstwijzigingen is dit niet nodig.

### Eenmalig installeren

| Programma | Waarvoor | Downloaden |
| --- | --- | --- |
| GitHub Desktop | De repository naar je computer halen en wijzigingen terugsturen, met knoppen in plaats van commando's | [desktop.github.com](https://desktop.github.com) |
| Visual Studio Code | Een teksteditor die Markdown en `hugo.yaml` overzichtelijk toont | [code.visualstudio.com](https://code.visualstudio.com) |
| Hugo (extended) | De site op je eigen computer bouwen en bekijken. Gebruik versie 0.152.2, dezelfde als GitHub. | Mac: `brew install hugo`. Windows: `winget install Hugo.Hugo.Extended` |

### Zo werk je

1. Open GitHub Desktop, log in en kies "Clone a repository". Kies BasBerk/zwc-dts.
2. Klik op "Current Branch" en dan "New Branch". Geef hem een naam als `uitslagen-december`.
3. Klik op "Open in Visual Studio Code".
4. Open in VS Code het menu Terminal en dan "New Terminal". Typ `hugo server` en druk op Enter.
5. Open in je browser `http://localhost:1313`. Dit is je eigen kopie van de site. Elke keer dat je een bestand opslaat, ververst de pagina vanzelf.
6. Klaar? Ga terug naar GitHub Desktop. Je ziet links je gewijzigde bestanden. Vul linksonder een korte omschrijving in en klik op "Commit to …".
7. Klik op "Publish branch" en daarna op "Create Pull Request". Je komt op github.com uit en gaat verder zoals beschreven bij "Pull request openen".

Ziet de lokale site er vreemd uit na veel wijzigingen? Stop Hugo met Ctrl+C, start `hugo server` opnieuw en ververs de browser met Ctrl+F5 of Cmd+Shift+R.

### Makkelijker: de dev container in VS Code

In de repository zit een kant-en-klare werkomgeving, een zogeheten dev container. Daarmee hoef je Hugo niet zelf te installeren: VS Code zet alles klaar en start de site vanzelf, zodat je je wijzigingen ziet voordat ze online gaan.

Eenmalig nodig:

- [Visual Studio Code](https://code.visualstudio.com)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (gratis voor persoonlijk gebruik en verenigingen). Start het na de installatie één keer op.
- In VS Code de extensie **Dev Containers** van Microsoft (via het blokjes-icoon links, zoek op "Dev Containers").

Zo werk je:

1. Haal de repository binnen met GitHub Desktop (stap 1 en 2 hierboven) en open de map in VS Code.
2. VS Code toont rechtsonder de melding "Reopen in Container". Klik erop. Zie je de melding niet? Druk op F1 en kies "Dev Containers: Reopen in Container".
3. De eerste keer duurt het een paar minuten, omdat de werkomgeving wordt gebouwd. Daarna start het binnen een halve minuut.
4. Hugo start automatisch. Open in je browser `http://localhost:1313`. Elke keer dat je een bestand opslaat, ververst de pagina vanzelf.
5. Klaar? Commit en publiceer je branch met GitHub Desktop of met het bronbeheer-icoon links in VS Code, en maak het pull request aan zoals hierboven.

Docker Desktop moet aan staan zolang je in de container werkt. Gebruik je Windows? Open de map dan vanuit WSL of gebruik GitHub Codespaces. Met Codespaces draait dezelfde container in je browser, zonder dat je iets installeert.

## Spiekbriefje

| Ik wil… | Waar | Hoe |
| --- | --- | --- |
| Een tikfout verbeteren | Het `.md`-bestand in `content/` | Potloodje, aanpassen, pull request, merge |
| Een nieuwsbericht plaatsen | `content/nieuws/` + foto's in `static/images/news/<onderwerp>/` | Foto's uploaden, nieuw bestand, pull request, merge |
| Een pagina in het menu zetten | `hugo.yaml` | Bestaande menu-regel kopiëren, spaties precies overnemen |
| Een sponsorlogo toevoegen | `static/images/logos/clients/` + `hugo.yaml` | Logo uploaden en vragen aan de beheerder om het in `hugo.yaml` te zetten |
| Zien of mijn wijziging online is | Tabblad Actions | Groen vinkje? Ververs zwc-dts.nl met Ctrl+F5 |
| Een fout ongedaan maken | Tabblad Pull requests, Closed | Revert, merge |

### Drie gouden regels

1. Gebruik bij twijfel altijd een pull request. Dan kijkt er nog iemand mee voordat het online gaat.
2. Kopieer van een pagina die al goed werkt. Dat voorkomt de meeste fouten.
3. Je kunt niets kapotmaken wat niet terug te draaien is. Elke versie blijft bewaard.

### Hulp vragen

Vastgelopen? Stuur de beheerder van de website een bericht met de link naar je pull request of naar het rode kruisje bij Actions. Daarmee is meestal in één oogopslag te zien wat er mis is.
