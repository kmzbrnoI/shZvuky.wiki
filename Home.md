Tento dokument popisuje adresářovou strukturu souborů hlášení.

Tento dokument vychází z [gDocs draftu](https://docs.google.com/document/d/1yRMwAen80X-6BiGtcwBgY5dSANnLn27QTWhpoL0XTj0/edit#heading=h.a3w3agv5llb2).

## Hlášení

* “(*gong*) (Vážení cestující:) Motorový osobní vlak (číslo 501521) ze stanice Čejč do stanice Ždánice přijede na kolej číslo 1. (Vlak odjíždí v 18 hodin 45 minut.) (*gong*)”
* “(*gong*) Osobní vlak (číslo 1262) směr Čejč odjede (v 18 hodin a 45 minut) z 5. Koleje. (*gong*)”
* “(*gong*) (Stanice Klobouky u Brna:) Osobní vlak (číslo 1262) směr Čejč (s odjezdem v 18 hodin a 45 minut) přijel na 15. kolej. (*gong*)”
* “(*gong*) (Vážení cestující:) Po koleji číslo 1 projede vlak, vlak není určen pro nástup cestujících! (*gong*)”

Texty v závorkách jdou vypnout/zapnout pomocí konfigurace hlášení.

### Speciální hlášení (adresář `spec`)

1. posun:
   * “Pozor, ve stanici se posunuje, dejte pozor!”
   * “Pozor, ve stanici se posunuje, dbejte zvýšené opartnosti.”
   * “Nevstupujte do kolejiště, probíhá posun.”
   * “Ve stanici se posunuje, nevstupujte do kolejiště!”
   * “Vážení cestující, u první koleje se posunuje, dbejte zvýšené opatrnosti.”
   * “Pozor, u 3. Koleje probíhá posun.”
2. nesahat
   * “Žádáme návštěvníky, aby se nedotýkali modelů.”
   * “Žádáme návštěvníky, aby se neopírali o kolejiště.”
3. intro
   * “Vítáme vás na výstavě železničních modelů.”

### Běžná hlášení (konkrétní adresáře níže)

1. `trainType`
2. `stations`
3. `numbers`
4. `parts`

## Hierarchie sad zvuků

V kořenu repozitáře se zvuky jsou adresáře se jmény zvuků a konfigurační soubor. Adresáře jsou typicky jména autorů (Veronika, Ivona, ...). Každé Raspberry má vybranou jednu sadu zvuků (v perzistentní konfiguraci). Zvuky se přehrávají z této sady, pokud se v sadě zvuk nenajde, přehrává se zvuk z rodičovské sady.

Každá sada má svůj konfigurační soubor v souboru config.ini.

Sady od sebe dědí. Pokud se v sadě cokoliv nenajde, hledá se to v rodiči (zvuky i konfigurace). Hierarchie může být libovolně hluboká, ale bez cyklů.

Konfigurační soubory jsou formátu ini.

## Konfigurace sady zvuků

Každá sada zvuků má u sebe konfigurační soubor formátu ini, který specifikuje parametry sady. Pokud je nějaký parametr sady nespecifikován, bere se hodnota z rodiče. Pokud hodnota není ani tak specifikována, bere se hodnota výchozí.

```ini
[Veronika]
base=Ivona

[sound]
gong=yes/no
salutation=yes/no
trainNum=yes/no
time=yes/no
```
