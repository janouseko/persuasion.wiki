# Význam
Modul přístrojů `incorporate_device` slouží k definování parametrů použitých akvizičních zařízení. 

# Použití
Pro záznam biosignálů byla využita akviziční zařízení, blíže popsaná v [Metodice pro hodnocení míry persvaze](). Pro účely stanovení míry persvaze z jimi naměřených dat je podstatné k časovým řadám záznamů přistupovat s individuálními vzorkovacími frekvencemi, aby byla zajištěna jejich synchronicita. Alternativní možností je všechny signály převzorkovat na společnou vzorkovací frekvenci. Signály v databázi záznamů jsou již převzorkovány na společnou vzorkovací frekvenci `FS`, činící 500 Hz. Dále je pro účely stanovení přesnosti odhadu persvaze důležité znát rozlišení jednotlivých biosignálů, k čemuž slouží definice parametrů `resolution` pro každý zpracovávaný biosignál. 

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem anotací. Informace o vzorkovací frekvenci jsou přidány formou importu konstanty `FS` z modulu `constants.py`. Informace o rozlišení jsou přidány formou `string` řetězců. 

`eeg_resolution`: je nastaveno na 2 uV pro každou z EEG elektrod (TP9, AF7, AF8, TP10).

`res_resolution`: je nastaveno jako bezrozměrná veličina kvůli tomu, že respirační křivka je snímána elasti

`hr_resolution`: je nastaveno na 1 BPM.

`temp_head_resolution`: je nastaveno na 0.1 °C.

`temp_hand_resolution`: je nastaveno na 0.1 °C.

`temp_ear_resolution`: je nastaveno na 1 °C.

`acc_resolution`: je nastaveno na 16-ti bitové rozlišení rozsahu +2G až -2G. 

`gyro_resolution`: je nastaveno na 16-ti bitové rozlišení rozsahu 1000°/s. 

`arousal_resolution`: je nastaveno na 1 %. 

`valence_resolution`: je nastaveno na 1 %. 

`marker_resolution`: je nastaveno na 1 %.  

# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.