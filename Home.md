# E-COMMERCE INVENTORY SYSTEM
Tere tulemast meie e-poe [laosüsteemi](  https://e-comm.tak22vapper.itmajakas.ee/dashboard) Wikisse! Meil on hea meel, et oled jõudnud siia ja soovid rohkem teada meie lahenduse kohta. 
## Projekti eesmärk
* AI kasutama õppimine
* AI abil laosüsteemi planeerimine ja struktureerimine, ideede korje ja valideerimine, programmeerimine
* Luua e-poe laosüsteem
## Lingid
* Figma: [Figma](https://www.figma.com/design/qcRZq6H3XwSagUuPyWkenO/Untitled?node-id=0-1&node-type=canvas&t=npqbDBKH0DxW9Cr9-0)
* Meie veebileht: [Meie veebileht](https://e-comm.tak22vapper.itmajakas.ee/dashboard)
## Meeskond
* Anne Ruusmann - koordinaator
* Kadi Antonov - dokumentatsioon
* Hendrik Aksalu - UI disain, dokumentatsioon
* Robin Vaga - dokumentatsioon
* Silvio Tsurkan - UI disain, Figma, Figma juhendamine
* Ken-Martti Paju - UI disain, Figma
* Otto Nuum - Front-end, Tailwind CSS
* Kevin Jašin - Back-end
* Jakob Vapper - Full-stack, Tailwind CSS, andmebaas
## Töövahendid
* Slack - suhtluskanal
* Figma - UI disain
* Tailwind CSS - disaini andmekogu, töö kiirendamiseks
* Tahvel - kiired visandused
* ChatGPT - ideede korje ja valideerimine, laosüsteemi planeerimine ja struktureerimine
* GitHub Copilot - programmeerimine, debuggimine
* MySQL Workbench - andmebaasi haldus
* VS Code - koodihaldus
* Laravel Herd - tööriist Laraveli kiireks ülesseadmiseks Windows arvutites
* Suur ekraan - ühistöö ja planeerimisel arutlemiseks
* Google Drive - AI vetsluste talletamine
## Projekti kulg
1. Esmane rollide jaotus
* Küsisime AI käest kuidas 8-liikemlises meeskonnas e-poe laosüsteemi loomisel rolle jagada.
* Tegime esmase rollijaotuse
2. AI abil töö planeerimine
* Küsisime AI käest kuidas e-poe laosüsteemi loomist planeerida. Küsisime põhiliste funktsionaalsuste kohta, palusime anda näiteid.
* Küsisime AI käest abi andmebaasi tabelite struktrueerimisel, palusime anda nii häid kui halbu näiteid.
* Küsisime AI käest milliseid funktsionaalsusi võiks automatiseerida ja mis on nende automatiseerimise plussid ja miinused.
> Mõtteid selle etapi kohta: Läksime küsimustega kohati väga spetsiifiliseks olukorras, kus meil ei olnud veel stack valitud.
3. AI abil peavaate funktsionaalsuste ja struktuuri väljatöötamine
* Küsisime AI käest kes on laosüsteemi kasutajad ja millised võivad nende rollid olla.
* Valisime välja laohalduri rolli ja palusime AI'l luua meile selle rolli jaoks _Use Case_'i.
* Küsisime AI käest millist infot võiks laoseisu jälgimise vaade sisaldada. Lasime AI'l luua visuaalse tabeli tulpade ja veergudega. Küsisime täpsustavaid küsimusi tabeli pealkirjade kohta. Lasime lisada veel ühe tulba. 
![image](https://github.com/user-attachments/assets/682aeddc-14fd-4f38-80fc-8f9ac9b69630)
* Arutlesime milliste pealkirjade järgi võiks saada tabelis olevat infot sorteerida
4. AI abil _Search Mask_'i struktuuri loomine
* Küsisime AI käest kuidas laohalduril oleks kõige mugavam tooteid otsida, palusime häid ja halbu näiteid _Search Mask_'idest.
* Lasime AI'l visuaalse kuvandi luua, arutasime mida lisaksime juurde ja mida muudaksime. Ütlesime AI'le mida muuta ja lasime uue visuaali luua.
![image (2)](https://github.com/user-attachments/assets/4e65219d-0262-4e3e-9911-4086290da55e)
* Arutasime milliste pealkirjade järgi võiks saada tabelis olevat infot filtreerida. Arutlesime kuidas otsing töötaks: osaline vaste esmalt nime ja siis kirjelduse põhjal. Küsisime AI'lt plusse ja miinuseid _autocomplete_'i otsingus kasutamisel.
5. Stacki valimine
* Otsustasime kasutada: Laravel (PHP, Blade), MySQL, Tailwind CSS, Zone, Figma.
6. Projekti ja Laraveli ülesseadmine
* Laadisime alla Laravel Herd tööriista isiklikesse arvutitesse.
* Jakob seadis üles GitHub _repository_, lõi Laravel'i abil projekti, ja lükkas selle GitHub'i ülesse.
* Laravel'i ülesseadmisel tekkinud probleemid: kooliarvutid ei lasknud Laravel Herd'i ilma administraatori õigusteta alla laadida, Linux arvutis ei olnud võimalik Laravel Herd'i alla laadida.
* Aega kulus ka PowerShell'is Git'i seadistamisele: installisime Git'i, lisasime GitHub konto andmed, lõime uue SSH võtme ja lisasime selle GitHub'is oma konto alla. Kloonisime projekti GitHub'ist.
* Panime andmebaasi ja lehe Zone'i üles.
7. UI disain Figmas
* Paralleelselt projekti ja Laravel'i ülesseadmisega tegid Silvio, Ken-Martti ja Hendrik Figmas meie projektile UI vaated.
* Teisel päeval vaadati disain üle ja tehti väiksemad muudatused.
8. Vajalike funktsioonide edasi planeerimine
* Panime kirja mõtteid kuidas asju edasi arendada, kui meil selleks aega peaks olema: "Telli" nupp, tellimise automatiseerimine, tarnijate vaade, sisselogimine, otsing koos filtreerimise ja sorteerimisega, kommenteerimise väli, tellimuste ajalugu.
![20241004_105708 1](https://github.com/user-attachments/assets/d8983fa6-38c5-4fe8-b3aa-ae8459087ca9)
9. Lisafunktsioonide ja UI disaini lisamine
* Hakkasime põhifunktsioonide kõrvale lisafunktsioone tegema.
* Hakkasime UI disaini lisama, _branch_'ide _merge_'imisel tekkis probleem, proovisime seda lahendada
10.Testimine, dokumenteerimine, analüüs
* Dokumentatsiooni kirjutamine GitHub Wiki's.
* Manuaalne testimimine, lõime _issue_'d
* Lighthouse test
![image (3)](https://github.com/user-attachments/assets/0dec021e-b8e1-4496-a0dc-4fac3350ae54)
* Eneseanalüüside kirjutamine
* ReadME faili loomine
## Analüüs
* Hendrik - Tegin tööd Figmaga: olin abiks loomisel ja disainimisel (Nt. AI abil lõin logo), vajadusel andsin nõu ning sain tuge ja uusi teadmisi (Nt. sidumine, teksti sisestamine, kujundite loomine). Projekti lõpupoole osalesin dokumentatsioonis. Meeskonnatöö osas õppisin kuulamist ning kaasamõtlemist. Kaasa võtan huvi õppida sügavamalt tundma Figmat ning huvi katsetada rohkem AI-ga. Alguses oli raske leida kuidas ma saaksin töösse panustada, kuid tiimikaaslaste jälgimine aitas mul leida mõtteid ning tunda ennast paremini. Proovisin lisada wikisse pilte aga Kadi sai sellega paremini hakkama.
* Robin - Õppisin kasutama rohkem AI'd keerulisemates olukordades, kuidas kasutada prompte, et leida vajalik info. Sain tuttavaks erinevate AI programmidega, mis töötasid mingil tasandil erinevalt. Meeskonnatöö oli sujuv ning meeskonnaliikmed olid abivalmis. Kaasa võtan siit selle, et hakkan AI-d kasutama rohkem igapäevaelus. Juurde sooviksin õppida üleüldist veebilehe üles seadmist.
* Jakob - Tegin esimest korda Laravel Herdi. Õppisin palju Laravellist ja jäin rahule :)
* Otto - Sain proovida testimist ja githubiga rohkem erroreid saada. Huvitav oli see et enne polnud teinud mitme inimsesega projekti teinud mis oli Zone's. Leidsin uusi probleeme mis võivad tekkida Zone'ga. Töö seletus/plaan oli keerulisem kui see tegelt oli.
* Kevin - Panin tööle esimest korda Laravel ja Herd. Tegin natuke disaini kasutades Talwind aga pärast seda me ei kasutanud, aitasin teisi nii palju kui sain, õppisin paremini tiimis töötada.
* Silvio - Mina olen teinud Figma desaini, ning juhatasin teis inimesi Figmas, selgitasin neilie mida peab tegema ja olen õppinud kuidas olla Figma juht, ning kuidas teha gruppi tõõd desain valdkonnas.
* Anne - Olles projektikoordinaator, seisin silmitsi mitmete väljakutsetega, kuid tänu AI kasutamisele suutsin luua ja järgida struktuuri palju efektiivsemalt. AI abi võimaldas mul automatiseerida teatud ülesandeid ja keskenduda olulistele aspektidele, mis muidu oleksid võtnud rohkem aega.

Olen aktiivselt osalenud dokumentatsiooni koostamises ja andmebaasi täiendamises, sealhulgas tarnijate tabeli loomises. Kasutades GitHubi, suutsin efektiivselt hallata ülesandeid, luues issuesid ja määrates neile täitjad. See aitas tagada, et kõik projekti liikmed oleksid kursis oma ülesannetega ja et tööprotsess kulgeks sujuvalt.

Eriti tahan rõhutada oma tiimi liikmete panust. Koostöine ja viisakas töökeskkond, mille nad aitasid luua ja hoida, mängis olulist rolli meie edus. Nende toimetulek ja abi inspireeris mind ja tõstis kogu meeskonna motivatsiooni.
* Kadi - Õppisin dokumenteerimist, sain seadistada Git'i Powershell'is, luua SSH võtme ja kloonida repo, osalesin arutlustes. Õppisin projekti planeerimise kohta ning kuidas AI abi kasutada töö planeerimisel.