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

Pro naše účely stačí do programu importoval vyrenderovaný .STL soubor listu. V programu je potřeba zapout zobrazení postraního sloupce s detaily. Pak v ** -> ** nechat určit těžiště listu. V pravém sloupci bude vypsáno někalik hodnot. Je potřeba vybrat hodnotu ```center of gravity``` a tu si zkpírovat. 

### Jupiter notebook
[Jupyter notebook](https://jupyter.org/) je interaktivní prostředí pro běh python skriptů. Pro výpočet těžiště listů s dalšími výztuhami máme připravený [notebook](***), do kterého stačí zadat těžiště listu získané z MeshLabu a pak parametry jednotlivých závaží. Předpokládá se, že tato závaží jsou dráty s konstantní hustotou a průměrem.

Ke každé výztuze je potřeba zadat následující informace:
* Hustotu
* Průměr drátu
* Polohu - vůči souradnicím modelu.

Po spuštění celého skriptu je na vypsaná výsledná poloha těžiště.