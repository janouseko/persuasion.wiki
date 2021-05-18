# Význam
Modul biosignálů `load_biosignals` slouží pro načtení záznamů biologických signálů a jejich uložení do pracovní databáze.

# Použití
Předzpracované a odšumněné signály v databázi záznamů jsou načteny a asociovány k identifikátorům performerů a recipientů. Každý performer je identifikován symbolem `P` a pořadovým číslem formátu `int`. Každý recipient je identifikován symbolem `R` a pořadovým číslem shodným s performerem. 

Je vytvořena časová osa pokrývající rozsah trvání performance. Signály v databázi záznamů jsou již převzorkovány na společnou vzorkovací frekvencí, činící 500 Hz.

Je vytvořena struktura pracovní databáze a naplněna její část asociovaná s přezpracovanými biologickými záznamy. Hierarchická struktura databáze respektuje [šablonu](https://drive.google.com/file/d/1uc2SFPpj8Pry_vkwLHHzDkcyqxr3AS_9/view?usp=sharing).

# Vstupy
Databáze biosignálů, formát `*.pickle`. Označení biosignálů je následující:

`timestamp`: časová osa experimentu, relativně vztažená k začátku performance. Vyjadřuje dobu uplynulou od začátku performance v sekundách.

`res`: záznam respirační křivky hrudního elastického snímače. Vyjadřuje relativní změny objemu hrudníku během dechového vzorce a je vyjádřena v mV.

`res_amp`: Hilbertovou transformací vypočítaná a následně vyhlazená amplituda respirační křivky. Vyjadřuje časový vývoj amplitudy dechové křivky, tedy jde o časový vývoj absolutních hodnot rozdílů sousledných vrcholů (při nádechu) a údolí (při výdechu) respirační křivky. Je bezrozměrnou veličinou. 

`res_freq`: Hilbertovou tranformací vypočítaná a následně vyhlazená frekvence dýchání. Vyjadřuje časový vývoj frekvence dýchání, jde tedy o časový vývoj obrácených hodnot period mezi dvěma sousedními vrcholy respirační křivky. Je vyjádřena v cyklech za minutu, cpm. 

`temp_head`: záznam teploty čela. Je vyjádřen ve stupních Celsia.

`temp_hand`: záznam teploty periferií, konkrétně ukazováčku nedominantní ruky probanda. Je vyjádřen ve stupních Celsia.

`temp_ear`: záznam teploty oblasti hlavy mezi ušním boltcem a spánkovou oblastí hlavy. Je vyjádřen ve stupních Celsia.

`hr`: časový vývoj srdečního rytmu. Je spočítán jako časový vývoj obrácené hodnoty periody po sobě jdoucích R-hrotů QRS komplexu v elektrokardiogramu. Je vyjádřen v počtu úderů za minutu, beat-per-minute, BPM.

`eeg_tp9`, `eeg_af7`, `eeg_af8` a `eeg_tp10`: záznam elektroencefalografických průběhů mozkové aktivity smínaný elektrodovým systémem 10-20 na lokacích TP9, AF7, AF8 a TP10. Záznamy jsou vyjádřeny v mikroVoltech. 

`acc_x`, `acc_y`, `acc_z`: průběhy lineárního zrychlení ve tří na sobě ortogonálních směrech. Akcelerometrická data přísluší snímači umístěném na hlavě probandů. Směr x odpovídá pohybu vpřed a vzad. Směr y odpovídá pohybu do stran. Směr z odpovídá pohybu nahoru a dolů. Průběhy jsou vyjádřeny v násobcích gravitačního zrychlení, tj. jejich jednotka je g. 

`gyro_x`, `gyro_y`, `gyro_z`: průběhy gyroskopického zrychlení ve třech vzájemně ortogonálních osách otáčení. Gyroskopická data přísluší snímači umístěném na hlavě probandů. Směr x vyjadřuje roll. Směr y vyjadřuje pitch. Směr z vyjadřuje yaw. Průběhy zrychlení ve směrech otáčení jsou vyjádřeny ve stupních za sekundu, °/s. 

`arousal`: průběh arousalu probandů, kontinuálně zaznamenávaného během performativní akce. Je vyjádřený v procentech, kdy 100% odpovídá maximálnímu arousalu a 0% žádnému.

`valence`: průběh valence probandů, kontinuálně zaznamenávané během performativní akce. Je vyjádřený v procentech, přičemž -50% odpovídá maximálně negativní valenci, 0% odpovídá neutrální valenci a +50% odpovídá maximálně pozitivní valenci. 

`marker`: obecná časová značka, jíž performeři a recipienti využívali pro označení mimořádné události během experimentů. V záznamech označuje převážně začátky a konce experimentů. Jde o binární veličinu, vyjádřenou v procentech. Stav 0% označuje běžnou situaci, stav 100% označuje výskyt mimořádné situace. 

# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.