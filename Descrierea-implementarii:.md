**Programul foloseste o reprezentare sub forma de graf pe baza de lista de adiacenta.**
### Citirea se face in functia `citire_automat`.
Astfel clasa Nod reprezinta caracteristicile unui nod al automatului, stare, numarul de legaturi (nrm) si Muchia de legatura cu ale sale caracteristici definite in clasa Muchie (id-ul nodului cu care se leaga muchia si litera transmisa prin intermediul ei).
Deci pentru fiecare nod din automat voi citi NRM legaturi, ale caror caracteristici sunt stocate in listele de adiacenta (leg, lit) ale clasei Muchie pe pozitii similare.
Dupa citirea datelor fiecarui nod, retin obiectul de tip nod in lista de obiecte automat, unde voi avea practic graful cu toate caracteristicile necesare.

### Verificarea cuvantului se face in functia `verifica_cv`

Aici initializez variabila ok cu 1 (presupun ca va accepta cuvantul) si plec de la nodul 0 (starea initiala). Pentru fiecare litera din cuvant verific daca se afla in lista de ponderi ai nodului (daca nodul are vreo legatura care accepta litera din cuvant), prin linia `indexMuchie = lista_ponderi.index(c)`, unde functia index(c) returneaza pozitia (indexul) caracterului c in lista de ponderi, care reprezinta a N-a muchie (unde N este variabila indexMuchie) ce se identifica cu nodul de legatura. In caz contrar, daca caracterul c nu se afla in lista de ponderi variabila ok va deveni 0 si cuvantul va fi respins.

In final avem 3 verificari:
`if ok==1 and automat[nod].stare is 'f':` - Daca au fost acceptate toate literele din cuvant si s-a ajuns in stare finala
`elif ok==0 and automat[nod].stare is 'f' and cuvant is '':` - Daca nu au fost acceptate toate literele cuvantului dar s-a ajuns in stare finala, adica automatul va accepta cuvantul vid.
Altfel cuvantul va fi respins
