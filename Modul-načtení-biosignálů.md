# Význam
Modul načtení biosignálů slouží pro načtení záznamů biologických signálů. 

# Použití
Předzpracované a odšumněné signály v databázi záznamů jsou načteny a asociovány k identifikátorům performerů a recipientů. Každý performer je identifikován symbolem `P` a pořadovým číslem formátu `int`. Každý recipient je identifikován symbolem `R` a pořadovým číslem shodným s performerem. 

Je vytvořena časová osa pokrývající rozsah trvání performance. Signály v databázi záznamů jsou již převzorkovány na společnou vzorkovací frekvencí, činící 500 Hz.

Je vytvořena struktura pracovní databáze a naplněna její část asociovaná s přezpracovanými biologickými záznamy. Hierarchická struktura databáze respektuje šablonu.

# Vstupy
Databáze biosignálů, formát `*.pickle`.