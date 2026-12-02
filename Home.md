<!-- ![](new.gif)-->
<!-- ![](updated.gif)-->
# EMS3 - Embedded Systems 3

Dit repository is bedoeld voor studenten en docenten van de opleiding Elektrotechniek van de Hogeschool Rotterdam en wordt gebruikt het studiemateriaal voor de cursus "EMS3 - Embedded Systems 3" te verspreiden.

**Let op! Documenten kunnen lopende de cursus nog aangepast worden.**

De informatie in dit repository is zoals alle mensenwerk niet foutloos, verbeteringen en suggesties zijn altijd welkom! Maak als je ons feedback wilt geven een [issue](https://github.com/HR-ELEKTRO/ems3/issues) aan.

## Voor je begint: pas je browserinstellingen aan!

In de pdf-bestanden die je op deze wiki vindt, wordt veel gebruik gemaakt van links naar specifieke locaties in andere pdf-bestanden. Om deze documenten te bekijken in de browser (in plaats van ze te downloaden) is het nodig om je browserinstellingen aan te passen, zie [https://hrelektrotechniek.bitbucket.io/pdf/](https://hrelektrotechniek.bitbucket.io/pdf/). **Doe dat nu meteen!**

## Cursushandleiding

- [Cursushandleiding\_EMS32.pdf](Cursushandleiding/Cursushandleiding_EMS32.pdf) om dubbelzijdig af te drukken.
- [Cursushandleiding\_EMS32\_ebook.pdf](Cursushandleiding/Cursushandleiding_EMS32_ebook.pdf) om online te bekijken.

## Benodigde software

De opdrachten worden thuis op een pc uitgevoerd. We maken daarbij gebruik WSL (Windows Subsystem for Linux). Een installatiehandleiding vind je [hier](Software_WSL). **Zorg dat je deze software vóór de eerste les geïnstalleerd hebt.**

## Benodigde hardware

Naast je eigen pc maak je ook gebruik van de MSP430G2 Launchpad die je ook al bij [EMS1](https://github.com/HR-ELEKTRO/ems1/wiki/) hebt gebruikt en de CC3220S Launchpad die je ook al bij [EMS2](https://github.com/Harry-Broeders/ems20/wiki) hebt gebruikt. Beide zijn, indien nodig, te koop in de [Hintshop](https://hintshop.hr.nl/ProductOverzicht.aspx?afdeling=1530160-10).

## Kwartaal 3

### Planning kwartaal 3

Een overzicht van alle leerdoelen van kwartaal 3 per week kun je hier vinden: [Opdrachten_Leerdoelen_Kwartaal_3.pdf](Opdrachten/Opdrachten_Leerdoelen_Kwartaal_3.pdf).
<!-- Daniel: Ik heb programmas, videos en verwijzingen gescheiden. Ik maak gebruik van de markdown table extensie om alles wat duidelijker neer te zetten. Wel dan even word-wrap uitzetten (alt-z). -->

<!-- Harry: Commentaar werkte niet goed op wiki. Vandaar aangepast-->
<!-- Harry: tabel is te breed voor wiki op github. Tabel gesplitst in 2 tabellen. -->

#### Presentaties kwartaal 3

| Week | Onderwerp                                   | Powerpoint                                                                         | Pdf                                                                             | Programma uit presentatie                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | 
| ---- | ------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | 
| 1    | Modules in C                                | [Week_3.1.pptx](Presentaties/Presentatie_EMS31_week_3.1.pptx) <!--Week_3.1.pptx--> | [Week_3.1.pdf](Presentaties/Presentatie_EMS31_week_3.1.pdf) <!--Week_3.1.pdf--> | [breuk.h](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk/breuk.h), [breuk.c](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk/breuk.c), [main.c](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk/main.c), [makefile](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk/makefile) en [CMakeLists.txt](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk/CMakeLists.txt). | 
| 2    | Unittesten en Git submodules                | [Week_3.2.pptx](Presentaties/Presentatie_EMS31_week_3.2.pptx) <!--Week_3.2.pptx--> | [Week_3.2.pdf](Presentaties/Presentatie_EMS31_week_3.2.pdf) <!--Week_3.2.pdf--> | [breuk-test.zip](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk-test.zip).                                                                                                                                                                                                                                                                                                                                                                                                                                             | 
| 3    | Dynamisch geheugenallocatie                 | [Week_3.3.pptx](Presentaties/Presentatie_EMS31_week_3.3.pptx) <!--Week_3.3.pptx--> | [Week_3.3.pdf](Presentaties/Presentatie_EMS31_week_3.3.pdf) <!--Week_3.3.pdf--> | [linked_list_static.c](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/linked_list_static/linked_list_static.c), [linked_list_dynamic.c](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/linked_list_dynamic/linked_list_dynamic.c)                                                                                                                                                                                                                                                            | 
| 4    | Trunk-based development met Feature flags   | [Week_3.4.pptx](Presentaties/Presentatie_EMS31_week_3.4.pptx) <!--Week_3.4.pptx--> | [Week_3.4.pdf](Presentaties/Presentatie_EMS31_week_3.4.pdf) <!--Week_3.4.pdf--> | <!-- [breuk-test-ci.zip](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk-test-ci.zip) -->                                                                                                                                                                                                                                                                                                                                                                                                                               | 
| 5    | Memory tests en test coverage               | [Week_3.5.pptx](Presentaties/Presentatie_EMS31_week_3.5.pptx) <!--Week_3.5.pptx--> | [Week_3.5.pdf](Presentaties/Presentatie_EMS31_week_3.5.pdf) <!--Week_3.5.pdf--> | [valgrindMemcheck](https://github.com/HR-ELEKTRO/ems3/tree/master/Programmas/valgrindMemcheck) , [breuk-test-coverage.zip](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Programmas/breuk-test-coverage.zip)                                                                                                                                                                                                                                                                                                                           | 
| 6    | Coding standards en static code analysis    | [Week_3.6.pptx](Presentaties/Presentatie_EMS31_week_3.6.pptx) <!--Week_3.6.pptx--> | [Week_3.6.pdf](Presentaties/Presentatie_EMS31_week_3.6.pdf) <!--Week_3.6.pdf--> | [foutje.c](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/Opdrachten/progs/cppcheck/foutje.c)                                                                                                                                                                                                                                                                                                                                                                                                                                           | 
| 7+8  | *In week 7 en 8 zijn er geen presentaties.* |                                                                                    |                                                                                 |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 

### Labopdrachten kwartaal 3

| Week | Onderwerp                                 | Labopdrachten                                                 | Videos                                                                                                                                                                                                                                                                                              | Verwijzingen                                                                                                                                                                                                                                                                                                  |
| ---- | ----------------------------------------- | ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | Modules in C                              | [Opdrachten_Week_3.1.pdf](Opdrachten/Opdrachten_Week_3.1.pdf) | [Linux Shell](https://mediasite.hro.nl/Mediasite/play/3a211e6310b944d2a69699739942de1a1d), [Opdracht 3](https://mediasite.hro.nl/Mediasite/play/7ff7119f87a84cebaccdf7a027fbdcc31d), [Opdracht 7/8](https://mediasite.hro.nl/Mediasite/play/f644b6ac46b9489eb96634814c16c8a11d)                     |                                                                                                                                                                                                                                                                                                               |
| 2    | Unittesten en Git submodules              | [Opdrachten_Week_3.2.pdf](Opdrachten/Opdrachten_Week_3.2.pdf) | <!--[breuk-test.mp4](https://mediasite.hro.nl/mediasite/Play/ce0b7245c91b4cc3b27f42db3d2ad66d1d), [TestMate.mp4](https://mediasite.hro.nl/mediasite/Play/fc8b4d592bdc4291b0ea8c1c708e23151d), [CMake-Test-Tools.mp4](https://mediasite.hro.nl/mediasite/Play/77e831fb96b54740a101f3e7f0a20c001d)--> |                                                                                                                                                                                                                                                                                                               |
| 3    | Dynamisch geheugenallocatie               | [Opdrachten_Week_3.3.pdf](Opdrachten/Opdrachten_Week_3.3.pdf) |                                                                                                                                                                                                                                                                                                     | Pointers: [EMS2_week1_lab2.pptx](https://github.com/Harry-Broeders/ems20/wiki/Presentaties/EMS20_week1_lab2.pptx). Structs: [EMS2_week2_lab1.pptx](https://github.com/Harry-Broeders/ems20/wiki/Presentaties/EMS20_week2_lab1.pptx) en [structs.htm](https://harrybroeders.bitbucket.io/hr/CXX01/structs.htm) |
| 4    | Trunk-based development met Feature flags | [Opdrachten_Week_3.4.pdf](Opdrachten/Opdrachten_Week_3.4.pdf) |                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                               |
| 5    | Memory tests en test coverage             | [Opdrachten_Week_3.5.pdf](Opdrachten/Opdrachten_Week_3.5.pdf) | [valgrind-demo.mp4](https://mediasite.hro.nl/mediasite/Play/d849ae973fd34801b101db044dc489be1d), [lcov-demo.mp4](https://mediasite.hro.nl/mediasite/Play/b67bc305834444eb8f911dbf1071c5b21d)                                                                                                        |                                                                                                                                                                                                                                                                                                               |
| 6    | Coding standards en static code analysis  | [Opdrachten_Week_3.6.pdf](Opdrachten/Opdrachten_Week_3.6.pdf) |                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                               |
| 7+8  |                                           | *Zie: eindopdracht kwartaal 3*                                |                                                                                                                                                                                                                                                                                                     |                                                                                                                                                                                                                                                                                                               |

### Eindopdracht kwartaal 3

De eindopdracht en de herkansing voor de eindopdracht van kwartaal 3 (Eindopdracht 1) vind je t.z.t. op Brightspace.

### Informatie kwartaal 3

- Informatie over Python, C, de EXP430G2 LaunchPad en de CC3220S Launchpad kun je vinden op de wiki's van [EMS1](https://github.com/HR-ELEKTRO/ems1/wiki) en [EMS2](https://github.com/Harry-Broeders/ems20/wiki).
- Jens Gustedt. *Modern C.* 2de ed. Manning Publications, 2019. ISBN: 978-1-61729-581-2. URL: [https://hal.inria.fr/hal-02383654/document](https://hal.inria.fr/hal-02383654/document). In dit gratis boek kun je gedetailleerde informatie over C vinden.
- Een gedetailleerde (Engelstalige) FAQ over de programmeertaal C is beschikbaar op: [http://c-faq.com/](http://c-faq.com/).
- Veel gedetailleerde informatie over C kun je ook vinden op: [http://en.cppreference.com/w/c](http://en.cppreference.com/w/c).
- Een dictaat over C waar nog aan wordt gewerkt vind je hier: [De programmeertaal C – een overzicht](https://github.com/HR-ELEKTRO/cprog/wiki).
- Documentatie van make: [make.html](https://www.gnu.org/software/make/manual/make.html).
- Documentatie van CMake: [CMake](https://cmake.org/documentation/).
- Lijst met datastructuren op Wikipedia: [List_of_data_structures](https://en.wikipedia.org/wiki/List_of_data_structures).
- Informatie en voorbeelden over dynamische geheugenallocatie in C: [Dynamic Memory Allocation in C using malloc(), calloc(), free() and realloc()](https://www.geeksforgeeks.org/dynamic-memory-allocation-in-c-using-malloc-calloc-free-and-realloc/).
- Animatie van verschillende datastructuren: [Visual Algorithms](https://visualgo.net/en).
- Gebruik van Git in Visual Studio Code: [Git in Visual Studio Code](https://code.visualstudio.com/docs/sourcecontrol/overview).
- Gebruik van Git in Code Composer Studio: [Git in Code Composer Studio](https://software-dl.ti.com/ccs/esd/documents/sdto_ccs_git-with-ccs.html).
- Zie ook filmpjes over het gebruik van Git in CCS op de [PEE20 wiki](https://bitbucket.org/HR_ELEKTRO/pee20/wiki/Home) <!-- - Plugin voor het gebruik van Gitflow in Visual Studio Code: [Gitflow](https://marketplace.visualstudio.com/items?itemName=vector-of-bool.gitflow).-->
- Het testframework GoogleTest dat we gebruiken met CTest: [GoogleTest](http://google.github.io/googletest/).
- Een statische analyse tool voor C/C++ code: [Cppcheck](http://cppcheck.sourceforge.net/). Er is ook een plug-in voor Visual Studio Code beschikbaar: [Cppcheck Plug-in](https://marketplace.visualstudio.com/items?itemName=NathanJ.cppcheck-plugin). Deze is al geïnstalleerd in WSL:EMS31.
- Informatie over de MISRA C Guidelines kun je vinden op: [MISRA](https://misra.org.uk/product/misra-c2025/).
- De Embedded-C-Coding-Standard van de [Barr Group](https://barrgroup.com) kun je [hier](Documenten/Barr_Group_2018_Embedded_C_Coding_Standard.pdf) vinden.
- De [SEI](https://www.securecoding.cert.org) CERT C Coding Reference Guide kun je [hier](Documenten/SEI_CERT_2016_C_Coding_Standard.pdf) vinden.
- De [IPA](https://www.ipa.go.jp) C Coding Standard kun je [hier](Documenten/IPA_2018_Embedded_System_development_Coding_Reference_guide.pdf) vinden.
- Tool om documentatie te genereren vanuit de sourcecode: [http://www.doxygen.org](http://www.doxygen.org/).
- Interessante marktstudie op het gebied van Embedded Systems: [Aspencore_2025_Embedded_Markets_Study.pdf](Documenten/Aspencore_2025_Embedded_Markets_Study.pdf).

### Tips en Tricks kwartaal 3

- Plug-in om samen te werken binnen Visual Code Studio: [Live Share](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare).
- [Git opzetten in WSL-distributie.](Software_WSL_git)
- Gebruik deze .gitignore file in Visual Studio Code projecten om je Git repository 'schoon' te houden: [.gitignore](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/gitignore_VSCode/.gitignore).
- Gebruik deze .gitignore file in Code Composer Studio projecten om je Git repository 'schoon' te houden: [.gitignore](https://raw.githubusercontent.com/HR-ELEKTRO/ems3/refs/heads/master/gitignore_VSCode/.gitignore).
- ...

## Kwartaal 4

### Studiemateriaal kwartaal 4

Harry Broeders. Dictaat Objectgeoriënteerd Programmeren in C++. 1ste ed.
Hogeschool Rotterdam, 2020. URL: [https://github.com/HR-ELEKTRO/cppprog/wiki](https://github.com/HR-ELEKTRO/cppprog/wiki). Dit dictaat wordt gebruikt bij de introductie in C++.

Joost Vennekens. Objectgericht ontwerpen. 1ste ed. De Nayer instituut, 2011.
URL: [https://people.cs.kuleuven.be/%7Ejoost.vennekens/DN/OO-UML-cursus.pdf](https://people.cs.kuleuven.be/%7Ejoost.vennekens/DN/OO-UML-cursus.pdf). Dit dictaat wordt gebruikt bij de introductie in UML.

### Planning kwartaal 4

Een overzicht van alle leerdoelen van week kwartaal 4 per week kun je hier vinden: [Opdrachten_Leerdoelen_Kwartaal_4.pdf](Opdrachten/Opdrachten_Leerdoelen_Kwartaal_4.pdf).

| Powerpoint                                                    | Pdf                                                         | Onderwerp                                         | Labopdrachten                                                 |
| ------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------- |
| [Week_4.1.pptx](Presentaties/Presentatie_EMS31_week_4.1.pptx) | [Week_4.1.pdf](Presentaties/Presentatie_EMS31_week_4.1.pdf) | Van C naar C++                                    | [Opdrachten_Week_4.1.pdf](Opdrachten/Opdrachten_Week_4.1.pdf) |
| [Week_4.2.pptx](Presentaties/Presentatie_EMS31_week_4.2.pptx) | [Week_4.2.pdf](Presentaties/Presentatie_EMS31_week_4.2.pdf) | User-defined Data Type in C++                     | [Opdrachten_Week_4.2.pdf](Opdrachten/Opdrachten_Week_4.2.pdf) |
| [Week_4.3.pptx](Presentaties/Presentatie_EMS31_week_4.3.pptx) | [Week_4.3.pdf](Presentaties/Presentatie_EMS31_week_4.3.pdf) | Templates                                         | [Opdrachten_Week_4.3.pdf](Opdrachten/Opdrachten_Week_4.3.pdf) |
| [Week_4.4.pptx](Presentaties/Presentatie_EMS31_week_4.4.pptx) | [Week_4.4.pdf](Presentaties/Presentatie_EMS31_week_4.4.pdf) | Overerving en polymorfisme                        | [Opdrachten_Week_4.4.pdf](Opdrachten/Opdrachten_Week_4.4.pdf) |
| [Week_4.5.pptx](Presentaties/Presentatie_EMS31_week_4.5.pptx) | [Week_4.5.pdf](Presentaties/Presentatie_EMS31_week_4.5.pdf) | Datastructuren                                    | [Opdrachten_Week_4.5.pdf](Opdrachten/Opdrachten_Week_4.5.pdf) |
| [Week_4.6.pptx](Presentaties/Presentatie_EMS31_week_4.6.pptx) | [Week_4.6.pdf](Presentaties/Presentatie_EMS31_week_4.6.pdf) | Algoritmen, performance en big-O-notatie          | [Opdrachten_Week_4.6.pdf](Opdrachten/Opdrachten_Week_4.6.pdf) |
| [Week_4.7.pptx](Presentaties/Presentatie_EMS31_week_4.7.pptx) | [Week_4.7.pdf](Presentaties/Presentatie_EMS31_week_4.7.pdf) | UML use cases en klassediagram                    | *Zie: eindopdracht kwartaal 4*                                |
| [Week_4.8.pptx](Presentaties/Presentatie_EMS31_week_4.8.pptx) | [Week_4.8.pdf](Presentaties/Presentatie_EMS31_week_4.8.pdf) | UML sequentie-, toestands- en activiteitendiagram | *Zie: eindopdracht kwartaal 4*                                |

### Eindopdracht kwartaal 4

De eindopdracht en de herkansing voor de eindopdracht van kwartaal 4 (Eindopdracht 2) vind je t.z.t. op Brightspace.

### Informatie kwartaal 4

- Hoe je een C++23 programma in WSL *zonder* CMake kunt compileren, runnen en debuggen vind je hier: [WSL_C++23](WSL_C++23).
- Op embedded.com verscheen in april 2020 een artikel waarin wordt betoogd dat het *nu* tijd is om over te stappen van C naar C++ voor het schrijven van embedded code: [https://www.embedded.com/3-reasons-to-transition-from-c-to-c/](https://www.embedded.com/3-reasons-to-transition-from-c-to-c/).
- In juni 2020 heeft Bjarne Stroustrup een artikel geschreven waarin hij de ontwikkelening van C++ beschijft tussen 2006 en 2020. Het eerste deel is vooral interessant voor mensen die van geschiedenis houden, maar daarna beschrijft hij de verandereningen in C++20 (die nog niet in het dictaat zijn opgenomen) en geeft hij een beeld van de toekomst van C++: [https://dl.acm.org/doi/pdf/10.1145/3386320](https://dl.acm.org/doi/pdf/10.1145/3386320).
- De styleguide die wij gebruiken bij het schrijven van C++ code kun je hier vinden: [https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md](https://github.com/isocpp/CppCoreGuidelines/blob/master/CppCoreGuidelines.md).
- Gratis boek: A Complete Guide to Standard C++ Algorithms: [https://github.com/HappyCerberus/book-cpp-algorithms](https://github.com/HappyCerberus/book-cpp-algorithms).
- Software waarmee je UML-diagrammen kunt ontwikkelen: [https://www.visual-paradigm.com/](https://www.visual-paradigm.com/). Je kunt gebruik maken van een 30 dagen license of van de gratis [community edition](https://www.visual-paradigm.com/editions/community/).