###### Scopul documentului (Document purpose)
      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Scopul acestui document este de a oferi o descriere completa a designului aplicatiei, astfel incat 
dezvoltatorii software sa poata intelege si construi produsul in concordanta cu asteptarile arhitectului.

###### Obiective (Objectives)
       
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Generarea unei imagini artistice, folosind doar geometrie fractalica, generare procedulara si algoritmica simpla.
###### Conținutul documentului (Document overview)
      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Informatii asupra arhitecturii proiectului.
###### Modelul datelor (Data Design)
       
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Structuri de date globale (Global Data Structure)<br> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Structuri de date de legătură (Linking Data Structure) <br> 
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Structuri de date temporare (Temporary data structure) <br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nu vom utiliza structuri de date temporare cu rol important sau care presupun un consum semnificativ de resurse de memorie. <br>
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Formatul fișierelor utilizate (File Formats) <br> 
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aplicatia foloseste fisiere .java  ca fisiere sursa si .txt (fisiere auxiliare, folosite eventual ca input).
###### Modelul arhitectural și modelul componentelor (Architectural and component-level design)
       
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Arhitectura sistemului (System Architecture) <br>
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Șabloane arhitecturale folosite (Architectural Patterns)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aplicatia nu este o aplicatie care urmeaza un anumit tip de arhitectura, fiind o aplicatie destul de simpla, care presupune doar alegerea unui algoritm de prelucrare de imagini si geometrie fractala.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Descrierea componentelor (Component Description)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Prelucrarea datelor pe care le primim la intrare se face in functia main, pe baza unui algoritm ales de noi.

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Restricțiile de implementare (Implementation Requirements)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aceasta aplicatie este o aplicatie de tip desktop, neputand fi accesata de pe platforme mobile.
###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Interacțiunea dintre componente (Component Interaction)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Deoarece nu sunt foarte multe resurse si nu este un program foarte complex, toate operatiile necesare se realizat in functia main. Se doreste folosirea unor bliblioteci java speciale pentru lucru cu imagini (java.awt), care ofera o interfata grafica pentru utilizator, dar si javax.imageio .  

###### Elemente de testare (Testing Issues)

###### &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Componente critice (Critical components)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pentru testare si obtinerea unei imagini cat mai artistice, am incercat mai multe variante ale algoritmului. 
          
