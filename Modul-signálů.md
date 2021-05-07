# Význam
Modul signálů zajišťuje odvození nových signálů s vysokou diagnostickou hodnotou z naměřených biosignálů. 

# Použití
Přestože se pro výpočet persvaze využívá řada zaznamenaných biosignálů, uložených v hierarchické struktuře pracovní databáze pod sekcí `record`, jejich samotné využití je pro výpočet nedostatečné. Modul biosignálů vypočítává šest nových signálů s vysokou diagnostickou hodnotou a ukládá je v hierarchické struktuře databáze do sekce `signal`. 

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem experimentu. Do nové sekce `signal` jsou vypočteny a přidány tyto signály:

`hr_smooth`: vyhlazená křivka tepové frekvence (vyhlazení je provedeno filtrací křivky Savitsky-Golay filtrem s oknem délky 50001 vzorků),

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