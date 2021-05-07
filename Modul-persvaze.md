# Význam
Modul pro výpočet odhadu persvaze na základě vyhodnocených parametrů biosignálů a signálů.

# Použití
Modul `estimate_persuasion.py` vypočítává odhad persvaze během performativní akce pro každou dvojici performer - recipient. 

# Vstup


# Výstup
Výstupem modulu je tabulka shrnující odhadovanou míru persvaze u každé dvojice performer - recipient. Odhad je vyjádřen v procentech, kdy 0% odpovídá žádné persvazi a 100% maximální persvazi. 

Součástí tabulky je také indikace persvazivnosti pro každý z parametrů, jenž vstupoval do persvazivního hodnocení. Hodnota `True` (nebo `1` v závislosti na zvoleném formátu výpisu tabulky, výchozím formátem je formát `True`/`False`) označuje, že na základě analýzy daného parametru se dá předpokládát, že během performační akce došlo k persvazivnímu působení. Hodnota `False` (nebo `O`) odpovídá opaku. 

Tabulka je vypsána třemi způsoby: 
* v konzoli Python IDE jako formátovaný prostý text
* v output.txt souboru pracovního adresáře jako tabelovaný text
* v output.html souboru pracovního adresáře jako HTML formátovaný text 
