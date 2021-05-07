# Význam
Modul pro výpočet odhadu persvaze na základě vyhodnocených parametrů biosignálů a signálů.

# Použití
Modul `estimate_persuasion.py` vypočítává odhad persvaze během performativní akce pro každou dvojici performer - recipient. 

# Vstup


# Výstup
Výstupem modulu je tabulka shrnující odhadovanou míru persvaze a sada grafů pro její analýzu na základě průběhů biosignálů, signálů a časových řad vypočítaných parametrů. 

## Tabulka
Prvním výstupem modulu je tabulka shrnující odhadovanou míru persvaze u každé dvojice performer - recipient. Odhad je vyjádřen v procentech, kdy 0% odpovídá žádné persvazi a 100% maximální persvazi. 

Součástí tabulky je také indikace persvazivnosti pro každý z parametrů, jenž vstupoval do persvazivního hodnocení. Hodnota `True` (nebo `1` v závislosti na zvoleném formátu výpisu tabulky, výchozím formátem je formát `True`/`False`) označuje, že na základě analýzy daného parametru se dá předpokládát, že během performační akce došlo k persvazivnímu působení. Hodnota `False` (nebo `O`) odpovídá opaku. 

Tabulka je vypsána třemi způsoby: 
* v konzoli Python IDE jako formátovaný prostý text
* v output.txt souboru pracovního adresáře jako tabelovaný text
* v output.html souboru pracovního adresáře jako HTML formátovaný text 

## Sada grafů
Druhým výstupem modulu je sada grafů ilustrujících průběhy biosignálů, signálů a časové řady vypočítaných parametrů pro dvojice performerů a jejich recipientů. Každý z grafů je optimalizován svým rozsahem hodnot tak, aby byl signál čitelný, tj. aby zaplňoval celý jemu vymezený prostor. (Průběhy je tedy třeba číst s respektem k jejím rozsahům na vertikální ose.) 

Sada grafů je vypsána jedním způsobem:
* v output.pdf souboru pracovního adresáře, každá strana odpovídá jednomu parametru, počet grafů na straně odpovídá počtu zúčastněných dvojic performerů a recipientů. 