**User Interface:**
--user interface poziadavka z M3: Make sure there are validations implemented on user interface, Your user interface should use either Facade layer or REST layer 
--There should be at least 2 roles in the system (e.g. Administrator, User). Each role should have some differences in user interface or in capabilities.

z M3 vyplyvaju nasledovne poziadavky, ktore by sme mali podla mna splnit v M2 facadeLayer, aplikacia by mala byt schopna poskytnut prezentacnej vrstve funkcie ako:
***

1. pridat novy objekt - lietadlo, steward, letisko, let do DB - vratane validacie paremetrov (dlzka, typ...)
2. zobrazit tabulku vsetky dostupnych entit: lietadlo, steward, letisko, let
3. Vyhladavat podla nejakej zvolenej premennej nad tabulkou

zakladny test/busniss use case - ktory by mal vediet nas system zvladnut v CASE! (aktualny cas 21.11.2016 14.00)
1. pridam 10 stewardov do systemu
***
2. pridam 4 letiska do systemu (BA, KE, TT, ZN)
***
3. pridam 2 lietadla do systemu (pozicia BA, lietadla x1 a x2)
***
4. vytvorim let z letiska BA do letiska KE, kde bude pracovat 5 vybranych stewardov, a poletia lietadlom x1 o 21.11.2016. 14:30 (odlet) - 15.30 (prilet)
***
5. dam si vyhladat volnych stewardov v case od 21.11.2016 16.30 - 18.30 - t.j. tych ktorych mam dostupnych (nenachadzaju sa v ziadnom aktivnom lete a su na nasom letisku v BA // ma steward poziciu kde sa prave nachadza??)
malo by sa mi zobrazit prave 5 stewardov, pretoze zvysnych 5 je v tom case v KE
***
6. Vytvorim let z letiska KE do BA o 21.11.2016 16.30 - 17:30 s 3 stewardmi (KE zostatok o 16.30 -  0 lietadiel / 2 stewardi)
***
7. vytvorim let z BA do ZN o 21.11.2016 17.00 - 17.45 so 4 stewardmi  (BA zostatok o 17.00  - 0 lietadiel / 1 steward)
***
8. dam si vyfiltrovat volne lietadla v case o 21.11.2016 18.00 - 22.00 v BA - vysledok 1 (priletelo lietadlo z KE a nema naplanovany ziaden dalsi let)
***
9. dam si vyfiltrovat volnych stewardov  v case o 21.11.2016 18.00 - 22.00  - vysledok 1 + 2 ktory prisli z KE
***
6. dam si vyfiltrovat volnych stewardov  v case o 21.11.2016 16:59 - 19:00  - vysledok 1 pretoze od 17.00 - 17.45 mi 4 odlietaju a uz ich nemam free
***
7. dam si vyhladat lietadla, ktore su volne v nejakom case a nachadzaju sa na nasom letisku (lietadlo sa nachadza na takom letisku kde prave doletelo (z letov vieme povedat kedy u nas pristane nejake lietadlo / uz u nas nejake je a nema naplanovane ziadne dalsie lety danom case)
***
8. vytvorim let zo ZN do BA v case o 21.11.2016 18.00 - 18:45 so 4 stewardmi
***
9. dam si vyfiltrovat volne lietadla v BA v case o 21.11.2016 00.00  - vysledok 2 (priletelo z ZN)
***
10. system by mi nemal povolit vytvorit let ked nemam dostupne lietadlo resp. let moze existovat ale ma svoj stav v systeme podla coho viem predpokladat okolnosti???
***
11. * system by ma mal upozornit ak s nejakym lietadlom pocitam v case x-y ale tento cas co i len v 1 minute prekryva prave iny let s totoznym lietadlom napr lietadlo prilieta do BA o 17.00 ale ja chcem ho pouzit o 16.55 na iny let
***
* b lietadlo nebude v case na nasom letisku - lietadlo letelo do KE a nebol vytvoreny let na jeho navrat
***
* c lietadlo ma naplanovany dalsi let ktory moze ohrozit jeho dostupnost u nas - t.j. chceme lietadla dostupne u nas o 02.00 ale nemali by sme ratat s lietadlom ktore o 23.00 let do ZN a neexistuje let ktory nam ho posle o 00.00 spat
***
* d letiskovy system pocita len s lietadlami ktore vieme ze sa u nas nachadzaju a nemaju naplanovany let prekryvajuci cas (t.j ak mi lietadlo odleti o 18-19 z BA do KE nemozem pocitat s lietadlom o 19.10 z BA do ZN lebo sa nachadza v KE)
***
12. so stewardami plati to iste co s lietadlami na danom letisku
***
13. do letu vieme pridavat pasazierov - meno pasaziera ma nezaujima - pocet pasazierov nesmie prekrocit kapacitu lietadla
-neexistuje let bez prideleneho lietadla (ak by existoval neviem don pridavat pasazierov pokial letu nepridelim lietadlo)
***

