# Návrh vyvážených listů

Na vyvážení listů je potřeba myslet už při jejich návrhu. Protože tištěná verze má ve výchozím stavu těžiště mimo správné umístění, je potřeba těžiště posunout pomocí závaží vložených do profilu listu. Model listu je modelován tak, aby náběžná hrana byla na ose Z souřadnicové soustavy.

## Určení polohy těžiště
Pro určení polohy listu s nějakým jádrem byl vymyšlen následující postup:

1. Vyrenderovat celý tištěný model
2. V programu MeshLab určit těžiště tištěné části (podrobnosti níže)
3. Vypočítaná data vložit do Jupyter notebooku (podrobnosti níže)
4. Nastavit polohu, průměr a hustotu vyplňujicích závaží
5. Určit celkové těžiště

### Používání MeshLabu
MeshLab [www.meshlab.net](http://www.meshlab.net/) je program pro práci s 3D síťemi. Do programu lze importovat STL soubor a následně na něm počítat různé parametry. 

Před začátkem výpočtu pozice těžiště v MashLabu je důležité mít aktuální verzi STL rotorového listu.

Pro naše účely stačí do programu importoval vyrenderovaný .STL soubor listu. (```File -> Import Mesh ...```) V programu je potřeba následně zapout zobrazení postraního sloupce s detaily (``` View -> Show Layer dialog ```). Pak v ```Filters -> Quality Measure and Computation -> Compute Geometric Computations``` nechat určit těžiště listu. V pravém sloupci bude vypsáno někalik hodnot. Je potřeba vybrat hodnotu ```Center of Mass``` a tu si zkpírovat.

![MeshLab](https://github.com/ThunderFly-aerospace/Auto-G2/raw/master/doc/wiki/meshlab_1.png)


### Jupyter notebook
[Jupyter notebook](https://jupyter.org/) je interaktivní prostředí pro běh python skriptů. Pro výpočet těžiště listů s dalšími výztuhami máme připravený notebook [rotor_cog.ipynb](https://github.com/ThunderFly-aerospace/Auto-G2/blob/master/doc/rotor_cog.ipynb), do kterého stačí zadat těžiště listu získané z MeshLabu a pak parametry jednotlivých závaží. Předpokládá se, že tato závaží jsou dráty s konstantní hustotou a průměrem.

Potřebné informace o tisknutelných částech:
 * Objem
 * Těžiště samotného rotorového listu

Ke každé výztuze je potřeba zadat následující informace:
* Hustotu
* Průměr drátu
* Polohu - vůči souradnicím modelu.

Pokud jedna z výztuh nebude využita je možné ji vypout nastavením nulového průměru.

Po spuštění celého skriptu je na vypsána předpokládaná a výsledná poloha těžiště.

### Bez Jupyter notebooku
Alternativně lze celkové těžiště počítat ručně bez použití Jupyter notebooku. Tato varianta velmi není doporučena, protože přináší obrovské množství vzniku chyb. 

Nejdříve je pomocí MeshLabu zjistit těžiště a objem (resp. hmotnost) vytištěného dílu. Následně je možné určit společné těžiště více objektů. Postup je popsán na [české wikipedii](https://cs.wikipedia.org/wiki/T%C4%9B%C5%BEi%C5%A1t%C4%9B#Ur%C4%8Dov%C3%A1n%C3%AD_polohy_t%C4%9B%C5%BEi%C5%A1t%C4%9B).
