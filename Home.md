# Aplicație pentru gestionarea de jocuri tip party games


## Introducere

Proiectul va realiza o platforma pentru gestionarea si participarea utilizatorilor la jocuri de petrecere in mediul online. Aplicatia va implementa
urmatoarele functionalitati: managementul utilizatorilor și al autentificării, crearea și configurarea camerelor de jocuri, afișarea de informații
despre acestea, managementul interfeței / layout-ului, dar si realizarea unui joc demo. Mai multe informatii sunt afisate pe pagina proiectului:
https://ocw.cs.pub.ro/courses/mps/proiect/proiect-2

## Membrii echipei

* **Diana Apostu-Croitoru** - Project Manager
* **Maria-Aurelia Cadar** - Developer
* **Olescu Andreea-Lorena** - Developer
* **Duca Stefania-Andreea** - Tester
* **Duta Ana-Maria** - Team Leader

## Tehnologii folosite

* **Baza de date** - MongoDB
* **Server** - Node.js + Express
* **Frontend** - ReactJS/Angular

## Document organizare
TODO

## Coding style

[JavaScript Coding Style](https://javascript.info/coding-style)

## Milestones
* Saptamana 8 - Alegerea tehnologiilor folosite, impartirea taskurilor
* Saptamana 9 - Realizare software quality assurance plan, realizarea container-ului pentru backend, stabilirea entitatilor pentru proiect

## Integration testing
* **Top-down**
Testarea top-down presupune integrarea și testarea modulelor începând cu cele de la nivelul cel mai inalt. Avantajul este că logica și flowurile principale de date sunt testate mai devreme, deci orice greșeala de design este depistată în timp util. 
Avantaje: complexitate redusa, potrivire pe tema proiectului, timp redus de implementare
      
## Abordări de Integrare

* **Integrarea verticală**
Integrarea verticală presupune crearea de componente cvasi-autonome. În acest scop, fiecare componentă va duplica părți din funcționalitatea celorlalte, inclusiv storage.
Avantajul este că, odată ce componentele au fost concepute și implementate în acest fel, ele pot fi integrate în sistem cu costuri și impact minim.

## Componente diferite in functie de utilizator
* **Registered - Admin** 

* Pagina de login
* Meniul aplicatiei - poate crea camere, poate schimba setarile camerelor

* **Registered - Player**

* Pagina de login
* Meniul aplicatiei - participa la joc activ, alege camera

* **Guest**

* Pagina de login
* Meniul aplicatiei - participa la joc in mod pasiv/activ in functie de setarile camerei

* **Backend + Baza de date**

## Standarde

·         Coding standards – Angular/ReactJS

·         Coding Documents standards – [Documentatie](https://nodejs.org/api/)

·         Test Standards – IEEE Standard for software test documentation

## Metrici
·         LOC  - liniile de cod care vor masura dimensiunea software-ului, complexitatea software-ului, timpii de executie,
          aplicarea metodologiei alese

## Managementul riscului
* **Principalele riscurile**:
<br /> Intarziere terminare task-uri din cauza timpului insuficient.
<br /> Membri ai echipei care nu au suficienta experienta/ lucreaza cu tehnologii noi si implementarea se realizeaza mai greu.
<br /> Numar mare de activitati(teme + proiecte).
<br />  Nepotrivire program membri echipa.
* **Posibile rezolvari**:
<br />  Organizarea mai buna a timpului este o posibila solutie.
<br />  Membrii echipei se ajuta la nevoie pentru a termina mai rapid.
<br />  Prioritizarea activitatilor.
<br />  Compromisuri pentru a organiza intalnirile       
## Raportarea problemelor și acțiuni de corecție

·  Pentru a raporta problemele din cadrul proiectului de MPS, vom folosi API-ul pus la dispozitie de github [Issues Github](https://docs.github.com/en/rest/reference/issues). API-ul Issues va permite vizualizarea și gestionarea problemelor,
inclusiv problemele asignate, comentariile, etichetele și reperele.

## Asigurarea calitatii
Asigurarea calitatii pentru acest proiect va include review-uri periodice, dupa fiecare etapa realizata, pentru a mimimaliza riscurile si pentru a evita eventualele probleme.

<br /> Procesul de review va include:
* Design Review
* Implemementation Review(review-ul componentelor- ce functii vom avea, ce tabele in baza de date vom crea, astfel incat sa a coperim toate cerintele)
* Code review(dupa scrierea fiecarei functii)
* Test case review(fiecare test case va fi revizuit de o a doua persoana pentru a avea 2 perspective)
* Reviewuri dupa fiecare intalnire in care prezentam statutul proiectului(informal)
* Review-ul documentelor finale

## Testing and Quality Check
<br /> Testele vor fi realizate pe baza scenariilor stabilite in etapa de planificare. La final vom realiza un document de testare intern vom acoperi calitatea testarii, rezultatele fiind discutate apoi in cadreul echipei pentru a ne asigura ca sistemul a fost integral testat.

## Revizii și audituri
Reviziile si auditurile vor fi realizate de catre membrii echipei.

## Software Development Process
<br /> 1. Etapa de cerinte: Vom analiza cerintele pentru a dezvolta planul de implementare al proiectului
<br /> 2. Etapa de proiectare: Pe baza cerintelor vom imparti pasii de dezvoltare in task-uri ce vor fi impartite in cadrul membrilor echipei pentru a fi implementati
<br /> 3. Etapa de implementare si testare: Vom implementa pasii discutati in etapa de proiectare si vom aduce schimbari in cazul in care in urma testarii se vor descoperi bug-uri sau daca vor aparea modificari din partea
## Training

* [Laboratoare PW](https://ocw.cs.pub.ro/courses/pw)
* [Laboratoare MPS](https://ocw.cs.pub.ro/courses/mps)
