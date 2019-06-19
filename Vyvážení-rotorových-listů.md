# Návrh vyvážených listů

Na vyvážení listů je potřeba myslet už při jejich návrhu. Protože tištěná verze má ve výchozím stavu těžiště mimo správné umístění, je potřeba těžiště posunout pomocí závaží vložených do profilu listu.

## Určení polohy těžiště
Pro určení polohy listu s nějakým jádrem byl vymyšlen následující postup:

1. Vyrenderovat celý tištěný model
2. V programu MESHLAB určit těžiště tištěné části (podrobnosti níže)
3. Vypočítaná data vložit do Jupiter notebooku
4. Nastavit polohu, průměr a hustotu vyplňujicích závaží
5. Určit celkové těžiště