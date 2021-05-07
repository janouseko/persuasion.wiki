# Význam
Modul načtení biosignálů slouží pro načtení záznamů biologických signálů. 

# Použití
Předzpracované a odšumněné signály v databázi záznamů jsou načteny a asociovány k identifikátorům performerů a recipientů. Každý performer je identifikován symbolem `P` a pořadovým číslem formátu `int`. Každý recipient je identifikován symbolem `R` a pořadovým číslem shodným s performerem. 

Je vytvořena časová osa pokrývající rozsah trvání performance. Signály v databázi záznamů jsou již převzorkovány na společnou vzorkovací frekvencí, činící 500 Hz.

Je vytvořena struktura pracovní databáze a naplněna její část asociovaná s přezpracovanými biologickými záznamy. Hierarchická struktura databáze respektuje šablonu.

# Vstupy
Databáze biosignálů, formát `*.pickle`. Označení biosignálů je následující:

`timestamp`: časová osa experimentu, relativně vztažená k začátku performance. Vyjadřuje dobu uplynulou od začátku performance v sekundách.

`res`: záznam respirační křivky hrudního elastického snímače. Vyjadřuje relativní změny objemu hrudníku během dechového vzorce a je vyjádřena v mV.

`res_amp`: Hilbertovou transformací vypočítaná a následně vyhlazená amplituda respirační křivky. Vyjadřuje časový vývoj amplitudy dechové křivky, tedy jde o časový vývoj absolutních hodnot rozdílů sousledných vrcholů (při nádechu) a údolí (při výdechu) respirační křivky. Je bezrozměrnou veličinou. 

`res_freq`: Hilbertovou tranformací vypočítaná a následně vyhlazená frekvence dýchání. Vyjadřuje časový vývoj frekvence dýchání, jde tedy o časový vývoj obrácených hodnot period mezi dvěma sousedními vrcholy respirační křivky. Je vyjádřena v cyklech za minutu, cpm. 