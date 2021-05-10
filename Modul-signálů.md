# Význam
Modul signálů `evaluate_signals.py` zajišťuje odvození nových signálů s vysokou diagnostickou hodnotou z naměřených biosignálů. 

# Použití
Přestože se pro výpočet persvaze využívá řada zaznamenaných biosignálů, uložených v hierarchické struktuře pracovní databáze pod sekcí `record`, jejich samotné využití je pro výpočet nedostatečné. Modul biosignálů vypočítává šest nových signálů s vysokou diagnostickou hodnotou a ukládá je v hierarchické struktuře databáze do sekce `signal`. 

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem experimentu. Do nové sekce `signal` jsou vypočteny a přidány tyto signály:

`hr_smooth`: vyhlazená křivka tepové frekvence (vyhlazení je provedeno filtrací křivky Savitsky-Golay filtrem s oknem délky 50001 vzorků),

`hr_smooth_derivation`: první derivace parametru `hr_smooth`, sloužící jako kvantifikátor rychlosti změn tepové frekvence,

`res_volume`: dechový objem, vypočtený jako násobek dechové amplitudy `res_amp` a dechové frekvence `res_freq`,

`acc_mag`: míra akcelerometrického zrychlení v každém okamžiku, spočítaná jako odmocnina součtu mocnin akcelerometrických zrychlení ve všech třech osách, tj. `acc_x`, `acc_y`,
 a `acc_z`,

`gyro_mag`: míra gyroskopického zrychlení v každém okamžiku, spočítaná jako odmocnina součtu mocnin gyroskopických zrychlení ve všech třech osách, tj. `gyro_x`, `gyro_y`,
 a `gyro_z`,

`impression`: odhad celkového dojmu v každém okamžiku performance, spočítaný jako součin arousalu `arousal` a valence `valence`. 

# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.