We ♥ Web met Trystian Offerman over werken met Styleguides, Design Systems en Componenten @Decathlon, van 13:00 - 14:00 in [MLH 01A40](https://www.hva.nl/locaties/muller-lulofshuis).
 
Design systems bij decathlon + hoe in een organisatie producten worden gemaakt

Decathlon = A retail sports company around the globe<br>
frans bedrijf in 79 landen online en offline. Offices in frankrijk en nederland<br>
E-commerce solution for the 16 biggest countries<br>
amsterdam gericht op e-commerce en data<br>
upper funnel: alles tot de checkout<br>
lower funnel: alles vanaf betalen + login en accounts<br>
aparte teams voor alle onderdelen van de website en achter de schermen<br>
Bijvoorbeeld een product page team heeft: engingeering manager, product manager, 2x designer, content design, ux design, 6x frontend engineers<br>
designers werken aan meerdere paginas

frontend stack: next.js.<br>
dat is een react framework 

Ze hebben 1 repository die elke dag gedeployed wordt naar alle landen. 

**Design system**

1 centrale plaats waar je je design voor je bedrijf regelt en code standaarden vast stelt voor een consistente user experience. Die van Decathlon heet vitamin play.<br>
De website die online staat is deprecated maar de nieuwe is nog niet openbaar toegankelijkheid.<br>
In hun design systeem staan al hun guidelines, herbruikbare componenten, modules, en templates zich bevinden.<br>
Het is multiplatform, heeft embedded design tokens, en heeft internationalisatie. Het is ook AA compliant, is available in meerdere themes, en heeft light en dark modes.

In de foundation staan kleuren, typografie, spacing, en meer. Deze worden omgezet in design tokens.<br>
Design tokens zijn core values, essential design elements. Deze worden vanuit figma omgezet naar custom variables.<br>
Zorgt ervoor dat design en engineering makkelijk kunnen communiceren.<br>
In het design system zitten ook al hun logos en informatie voor emails. Het wordt ook gebruikt in de winkels zelf, bijvoorbeeld op schermen en kassas.<br>
Design system is een grote investering om te maken en gebruiken. Ze hebben er toch voor gekozen vanwege consistentie, want zonder designs systeem gaat dat moeilijk. Een design systeem maakt design en development ook efficienter. Je kan op die manier ook makkelijk in 1 keer overal een element updaten. Samenwerken tussen design en engineering wordt er ook makkelijker van. De kwaliteit van de UI wordt ook hoger. Het maakt alles ook meer accesible. Onboarding en training wordt ook makkelijker.

vitamin-play-web<br>
drie frameworks. Meerdere frameworks maakt een design system langzamer. Dat is niet aan te raden.<br>
Wordt gebruikt als npm package. Meerdere versies.

In hun front end library hebben ze nu:
* colors
* assets
* icons
* borders, spacing, animaties
* components

system-level componenten horen in een design system. Dat zijn alleen de designs en hoe ze werken.<br>
Componenten die vaker worden gebruikt kunnen ook in een design system, maar niet altijd.<br>
Een component moet compostable, flexible, consistent, goed gedocumenteerd, stabiel, en accessible zijn.

Niet in een design system:
* pagina of flow specifieke UI hoort
* Complete paginas
* Iets wat gelinkt is aan de backend
* Iets dat maar 1 keer gebruikt word
* Expirimenten
* Iets dat specifiek is aan een product

Een design systeem moet niet specifiek zijn aan een bedrijf.

Hoe georganiseerd binnen een organisatie?<br>
Aparte teams


