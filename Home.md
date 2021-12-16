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


## Resurse folosite

* [Laboratoare PW](https://ocw.cs.pub.ro/courses/pw)

## Milestones
* Saptamana 8 - Alegerea tehnologiilor folosite, impartirea taskurilor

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

* **Standarde**

·         Coding standards – Angular/ReactJS

·         Coding Documents standards – [Documentatie](https://nodejs.org/api/)

·         Test Standards – IEEE Standard for software test documentation

* **Metrici**
·         LOC  - liniile de cod care vor masura dimensiunea software-ului
