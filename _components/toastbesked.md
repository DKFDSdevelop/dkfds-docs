---
permalink: "/komponenter/toastbesked/"
redirect_from:
- "/komponenter/notifikation/"
- "/kode/komponenter/notifikation/"
- "/eksempel/notification/"
- "/eksempel/notification-success/"
- "/eksempel/notification-warning/"
- "/eksempel/notification-error/"
- "/eksempel/notification-info/"
- "/kode/komponenter/toastbesked/"
layout: styleguide
category: komponenter_menu
subcategory: Komponenter
title: Toastbesked
lead: Toastbeskeder viser aktuel information og dukker op på skærmen i det øjeblik, de bliver relevante. Toastbeskeder vises typisk som reaktion på brugerinteraktion.
description: 
tags:
- toast
- toastbesked
- notifikation
- besked
tabs: "Retningslinjer, kode, web component"
---

{% include tabs.html guidelines=true code=true web_component=true %}

{% include code/preview-box.html component="toastbesked" title="Eksempel på toastbesked" classes="intro-example" %}

{% include anchorlinks.html guidelines="Toastbesked" code="Toastbesked_Kode" webcomponent="Toastbesked_Web_Component" %}

<!--split-->

## Sådan bruges komponenten {#{% include create-id.html heading="Sådan bruges komponenten" %}}

### Anvendes til {#{% include create-id.html heading="Anvendes til" %}}

At gøre brugeren opmærksom på vigtige oplysninger, ofte relateret til brugerens aktuelle aktivitet.

### Anvendes ikke til {#{% include create-id.html heading="Anvendes ikke til" %}}

Brug {% include links/component-guideline-link.html linktext="Beskeder (alerts)" %}, hvis en besked skal placeres som en del af indholdet på siden.

Brug ikke toastbeskeder til at markere fejlindtastning i et specifikt felt. Brug da {% include links/component-guideline-link.html linktext="fejlmeddelelser" %} i stedet.

Brug modal dialog – ikke toastbeskeder – til at give brugerne information om en potentielt kritisk handling. Dermed risikerer brugeren ikke at overse eller misforstå beskeden.

Kritiske beskeder eller lange beskeder, hvis toastbeskeden er tidsindstillet og forsvinder automatisk. Det gør det vanskeligt for brugere, som fx gør brug af hjælpeteknologier, at læse meddelelsen før den forsvinder.

### Vejledning {#{% include create-id.html heading="Vejledning" %}}

Til forskel fra {% include links/component-guideline-link.html linktext="Beskeder (alerts)" %} som er placeret som en del af sideindholdet, placeres toastbeskeder ovenpå selve siden.

Vær opmærksom på at toastbeskeder hurtigt kan gå fra at opfattes som nyttige til at opfattes som anmassende og påtrængende, så overvej nøje om det er denne komponent, der er det rigtige valg.

Gør informationen i toastbeskeden aktiv og handlingsanvisende, så brugeren forstår, hvad der er behov for eller hvad den aktuelle status er.

Brug ord og begreber, som brugeren kan genkende fra løsningen.

Skriv kort og præcist og undgå tekniske beskeder, der kan forvirre brugeren.

Brug beskeder til at øge brugerens forståelse for løsningen.

Tilføj ikke interaktivt indhold som links ol. på toastbeskeden, da der kan opstå udfordringer i forbindelse med tilgængelighed.

Når toastbeskeden vises, kan man lade den forsvinde igen, men vær opmærksom på at efterleve succeskriteriet 2.2.1 ({% include links/external-link.html linktext="W3C (WCAG 2.1): Understanding SC 2.2.1: Timing Adjustable (Level A)" classes="d-inline pt-1 pb-2" %}).

Vis den nyeste toastbesked øverst. Hvis der kan være flere toastbeskeder vist ad gangen og rækkefølgen er vigtig, så tilføj et tidsstempel til toastbeskeden.

## Varianter {#{% include create-id.html heading="Varianter" %}}

{:#succes}
### Succes

{% include code/preview-box.html component="toastbesked-success" title="Eksempel på notifikation med succesfarver" code="/komponenter/toastbesked/#succes-kode" %}

{:#advarsel}
### Advarsel

{% include code/preview-box.html component="toastbesked-warning" title="Eksempel på notifikation med advarselsfarver" code="/komponenter/toastbesked/#advarsel-kode" %}

{:#fejl}
### Fejl

{% include code/preview-box.html component="toastbesked-error" title="Eksempel på notifikation med fejlfarver" code="/komponenter/toastbesked/#fejl-kode" %}

{:#information}
### Information

{% include code/preview-box.html component="toastbesked-info" title="Eksempel på notifikation med infofarver" code="/komponenter/toastbesked/#information-kode" %}

{:#uden-broedtekst}
### Uden brødtekst

{% include code/preview-box.html component="toastbesked-onlyheading" title="Eksempel på notifikation uden brødtekst" %}

<!--split-->

## Installation {#{% include create-id.html heading="Installation" append="-kode" %}}

### HTML Struktur {#{% include create-id.html heading="HTML Struktur" append="-kode" %}}

{% include code/syntax.html component="toastbesked-info" copybutton=true %}

Kopiér ovenstående kode for at indsætte én toastbesked.

Bemærk at ovenstående har class `show` som default. Der følger en animation med når en toastbesked vises, som kommer ved at man ændrer klasserne  i følgende flow:
1. `hide`
2. `showing`
3. `show`

Ved at bruge nedenstående javascript vil dette komme ud af boksen. Men bemærk at en toastbesked bør have class `hide` fra start.

#### Placering
Toastbeskeder placeres i en div med class `toast-container` og attributter `aria-live="assertive"`, `aria-atomic="false"` og `aria-relevant="additions"`. Denne div placeres som første element i `<main>`.

{% highlight html %}
<main id="main-content">
    <div class="toast-container" aria-live="assertive" aria-atomic="false" aria-relevant="additions">
        <!-- Placer toastbeskeder her -->
    </div>
    ...
</main>
{% endhighlight %}

{% include links/example-link.html linktext="Se fungerende eksempel på implementering af toastbesked" %}

### Javascript {#{% include create-id.html heading="Javascript" append="-kode" %}}
Der medfølger Javascript til komponenten, som man kan vælge at bruge. 

#### Vis
Når en toastbesked vises, ændres class fra `hide` til `showing` og til sidst `show`.

{% highlight javascript %}
let toast = new DKFDS.Toast(document.getElementById('TOAST-ID'));
toast.show();
{% endhighlight %}

#### Skjul
Når en toastbesked skjules, ændres class fra `show` til `hide`.

{% highlight javascript %}
let toast = new DKFDS.Toast(document.getElementById('TOAST-ID'));
toast.hide();
{% endhighlight %}

## Succes {#{% include create-id.html heading="Succes" append="-kode" %}}

{% include code/syntax.html component="toastbesked-success" link=true copybutton=true guidelines="/komponenter/toastbesked/#succes" %}

## Advarsel {#{% include create-id.html heading="Advarsel" append="-kode" %}}

{% include code/syntax.html component="toastbesked-warning" link=true copybutton=true guidelines="/komponenter/toastbesked/#advarsel" %}

## Fejl {#{% include create-id.html heading="Fejl" append="-kode" %}}

{% include code/syntax.html component="toastbesked-error" link=true copybutton=true guidelines="/komponenter/toastbesked/#fejl" %}

## Information {#{% include create-id.html heading="Information" append="-kode" %}}

{% include code/syntax.html component="toastbesked-info" link=true copybutton=true guidelines="/komponenter/toastbesked/#information" %}

<!--split-->

{% include web-component-shared-text/web-components-beta.html %}

{% include containers-for-code-and-examples/top-example-and-show-code-in-box.html example="fds-toast" subheading_tag="h2" collapsable=false %}

## Om denne komponent {#{% include create-id.html heading="Om denne komponent" append="-webcomponent" %}}

{% include web-component-shared-text/intro-shadow-dom.html %}

## Varianter {#{% include create-id.html heading="Varianter" append="-webcomponent" %}}

### Uden brødtekst {#{% include create-id.html heading="Uden brødtekst" append="-webcomponent" %}}

{% include containers-for-code-and-examples/top-example-and-show-code-in-box.html example="fds-toast-only-heading" heading_tag="h4" subheading_tag="h5" %}

## Konfiguration {#{% include create-id.html heading="Konfiguration" append="-webcomponent" %}}

### fds-toast {#{% include create-id.html heading="fds-toast" append="-webcomponent" %}}

#### Attributter

{:.table .table--responsive-headers}
| Attribut           | Beskrivelse                                                                                                                                                                                                   |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| variant            | Sæt toastbeskedens type. Gyldige værdier er `info`, `success`, `warning` og `error`. Default er `info`.                                                                                                       |
| close-label        | Sæt teksten på luk-knappen. Teksten er skjult visuelt, men læses op af skærmlæsere. Default er `Luk`.                                                                                                         |
| default-visibility | Sæt til `visible` for at vise beskeden med det samme, når komponenten tilføjes til siden. Efterfølgende ændringer har ingen effekt. Toastbeskeden er skjult som default, indtil funktionen `show()` anvendes. |

#### Slots

{:.table .table--responsive-headers}
| Slot    | Beskrivelse                                                                                                                            |
|---------|----------------------------------------------------------------------------------------------------------------------------------------|
| icon    | Brugerdefineret ikon i toastbeskedens venstre side. Hvis slottet ikke anvendes, genereres der automatisk et ikon baseret på `variant`. |
| heading | Overskrift til toastbeskeden.                                                                                                          |
| content | Toastbeskedens indhold.                                                                                                                |

Bemærk: Når der anvendes et eget ikon, genereres der ikke automatisk et skærmlæserlabel. Sæt i stedet `aria-label` direkte på ikonet.

Bemærk: Hvis der er en overskrift, bruges dens tekst automatisk som beskrivelse af luk-knappen for skærmlæsere, så det er tydeligt, hvilken besked knappen lukker.

#### Funktioner

{:.table .table--responsive-headers}
| Funktion | Beskrivelse          |
|----------|----------------------|
| show()   | Vis toastbeskeden.   |
| hide()   | Skjul toastbeskeden. |
