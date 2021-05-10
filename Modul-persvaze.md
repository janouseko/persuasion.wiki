# Význam
Modul pro výpočet odhadu persvaze `estimate_persuasion.py` na základě vyhodnocených parametrů biosignálů a signálů.

# Použití
Modul `estimate_persuasion.py` vypočítává odhad persvaze během performativní akce pro každou dvojici performer - recipient. 

# Vstup
Vstupem modulu je pracovní databáze, vytvořená předchozím modulem `add_units_and_explanation.py`. Z jejích dat modul vypočítává nové parametry, sloužící pro odhad persvaze:

`star_equality`: vypočítá, zda se rovnají počty začátků arousalů performera a recipienta. Nabývá hodnoty `True` v případě rovnosti, `False` v případě nerovnosti. 

`enar_equality`: vypočítá, zda se rovnají počty konců arousalů performera a recipienta. Nabývá hodnoty `True` v případě rovnosti, `False` v případě nerovnosti. 

`recp_val_diff`: vypočítá, zda pro všechny emotivně zabarvené úseky performance platí, že pro ně recipient indikoval zápornější hodnotu valence, než pro jím předcházející úseky performance. Nabývá hodnoty `True` v případě, že toto platí pro všechny úseky, `False` v případě, že neplatí. 

`tot_acc_diff`: vypočítá, zda se performer a recipient víceméně shodují v celkovém množství pohybu hlavy vyjádřené lineárním zrychlením. V případě, že se víceméně shodují, nabývá parametr hodnoty `True`. V případě, že se liší výrazně, nabývá hodnoty `False`. 

`hr_corr`: vypočítá, zda spolu korelují performerova a recipientova srdeční frekvence. Pokud ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`.

`hand_temp_corr`: vypočítá, zda spolu korelují performerova a recipientova teplota prstu. Pokud ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`.

`ars_invval_corr`: vypočítá, zda spolu korelují hodnota performerova arousalu a hodnota invertované recipientovy valence. Pokud ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`.

`ars_corr`: vypočítá, zda spolu korelují performerův a recipientův arousal. Pokud ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`.

`head_temp_corr`: vypočítá, zda spolu korelují performerova a recipientova teplota hlavy. Pokud ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`.

`ars_act_mean_corr`: vypočítá, zda spolu korelují performerův a recipientův průměrný arousal ve všech úsecích performance. Pokud ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`.

`gyro_tot_act_corr`: vypočítá, zda spolu korelují performerův a recipientův pohyb hlavy vyjádřený úhlovým zrychlením. V případě, že ano, nabývá parametr hodnoty `True`. V případě, že ne, nabývá hodnoty `False`. 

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