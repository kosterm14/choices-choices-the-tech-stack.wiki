## De Opdracht
Kies een andere tech-stack voor het ontwerpen en bouwen van een website voor een opdrachtgever.

## Doel van deze opdracht
Bij FDND is het belangrijk dat studenten [framework agnostisch](https://dev.to/stefannieuwenhuis/3-reasons-why-i-went-framework-agnostic-and-why-you-should-do-that-too-2o37) worden opgeleid. Het doel van deze opdracht is om te leren wat de verschillen en overeenkomsten zijn tussen tech-stacks.

## Tech-Stack
Een tech-stack is het woord voor een combinatie van een Content Management System (CMS) en een Framework. Vooraf hebben we al verschillende tech-stacks gebruikt. Vorige sprint bijvoorbeeld gebruikte ik [Hygraph](https://hygraph.com/) als CMS en [Sveltekit](https://kit.svelte.dev/) als Framework.

### Content Management System
> Een Content Management System (CMS) is een softwaretoepassing waarmee gebruikers digitale inhoud kunnen maken, bewerken, organiseren en publiceren op websites en andere online platforms. Het biedt een gebruiksvriendelijke interface voor niet-technische gebruikers en ondersteunt functies zoals gebruikersbeheer, publicatieplanning en themabeheer. CMS-systemen vereenvoudigen het beheer van webinhoud en maken het toegankelijk voor een brede doelgroep.

### Framework
> Een framework is een gestructureerde en herbruikbare basis voor het ontwikkelen van softwaretoepassingen. Het bevat vooraf gedefinieerde codebibliotheken, hulpmiddelen en ontwerpstandaarden die ontwikkelaars kunnen gebruiken om efficiënter en consistenter software te bouwen. Frameworks versnellen ontwikkelingsprocessen, verminderen herhaaldelijk werk en helpen bij het oplossen van veelvoorkomende problemen, waardoor ze waardevolle hulpmiddelen zijn voor softwareontwikkeling.

## Jamstack
Omdat het belangrijk is dat we framework agnostisch zijn heb ik ervoor gekozen zowel een CMS als een Framework te gebruiken die beide nieuw voor me zijn.

Ik heb [Jamstack](https://jamstack.org/) gebruikt om een overzicht te krijgen van Content Management Systems en Frameworks en heb hieruit een paar opties gekozen.

### CMS
Ik keek meteen naar React based Content Management Systems. Dit omdat ik in een college op school erachter kwam dat er veel meer front-enders zijn die React doen. Ik dacht dus meteen, dit moet ik kunnen.

<img src= "https://github.com/kosterm14/choices-choices-the-tech-stack/assets/61830362/23f9bd29-6848-40f6-b247-f810ba2fd49f" width= 30%>

Ik koos drie Javascript & React based opties:
* [Next.js](https://jamstack.org/generators/next/)
* [React Static](https://jamstack.org/generators/react-static/)
* [Gatsby](https://jamstack.org/generators/gatsby/)

Ik heb voor- en nadelen onderzocht en kwam er toen op dat Gatsby niet slim zou zijn door de grote learning curve wat betreft GraphQL aangezien ik hier nauwelijks mee gewerkt heb. Ook kwam ik erachter dat Gatsby statische websites genereert en dit was niet wat ik wou. React static leek me een goede optie door de snelle laadtijden maar het leek me beter deze niet te gebruiken omdat ik niet van plan was een statische website te maken. Dit liet me met Next.js als laatste optie en de dynamische routing trok me wel aan omdat dit erg handig was vorige sprint met SvelteKit. Ik koos ervoor Next.js te kiezen ondanks de grote learning curve die deze CMS ook heeft.

## Framework
Ik koos weer drie opties:
* [Wordpress](https://jamstack.org/headless-cms/wordpress/)
* [Sanity](https://jamstack.org/headless-cms/sanity/)
* [Google Drive CMS](https://jamstack.org/headless-cms/google-drive-cms/)

Na me wat meer te verdiepen in de Frameworks kwam ik erachter dat Wordpress PHP templates gebruikt. Dit is dus geen optie meer aangezien ik geen PHP kan of ga leren. Ik was aan het kijken naar Sanity en zag dat de manier waarop de datavelden opgezet zijn erg duidelijk en overzichtelijk waren (zie afbeelding). Ik kwam er toen achter dat een medestudent ook Sanity gebruikte. Ik zou dus mijn ervaringen met hem kunnen delen en het idee dat ik iemand had om hulp te vragen indien nodig vond ik rustgevend. Ik heb er toen voor gekozen Sanity te gebruiken als Framework.

<img src= "https://github.com/kosterm14/choices-choices-the-tech-stack/assets/61830362/97842451-8f4b-4c10-9151-41b28e39ac65" width= 40%>

## Keuze
Ik heb dus ervoor gekozen een tech-stack te gebruiken van Next.js en Sanity. Ik kwam met dit idee naar Cyd voor advies en ze gaf toen aan dat React overkill zou zijn voor dit project. Ook heeft het een grote learning curve en ze gaf toen aan dat ik beter een Vue-based CMS kan kiezen omdat ik dit dichter bij Svelte is (dit gebruikte we vorige sprint). Ze stelde [Nuxt](https://jamstack.org/generators/nuxt/) en [Vuepress](https://jamstack.org/generators/vuepress/) voor.

Ik kwam erachter dat Vuepress statische websites genereert en Nuxt wel de optie heeft voor dynamiche websites en koos er toen voor Nuxt te gebruiken als CMS

Mijn uiteindelijke tech-stack is dus Nuxt + Sanity.

## Definitions of Done
Deze opdracht is done als:

 - [ ] Je hebt verschillende frameworks en tools onderzocht en uitgeprobeerd
 - [ ] Je hebt je onderzoek gedocumenteerd in de Wiki
 - [ ] de website staat op Github en heeft een live url