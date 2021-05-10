# Význam
Modul analýzy `analyse.py` vypočítává přes 40 parametrů biosignálů a signálů, sloužících pro vyhodnocení persvazivity performance. Těmito parametry rozšiřuje pracovní databázi. 

# Použití
Modul analýzy v sobě obsahuje řadu funkcí pro výpočet deskriptivních parametrů z původních biosignálů i z nich odvozených signálů. Obsahuje rovněž definici spektrálních pásem elektroencefalografického signálu a definice funkcí pro výpočet absolutní energie v těchto pásmech. Detailní popisy jednotlivých parametrů včetně jejich datových typů jsou uvedeny níže.

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem chování `evaluate_behaviour.py`. Do strukturované databáze jsou následně v sekci `analysis` přidány následující parametry:

* `arousal_is_start`: proměnná typu `bool` nabývající hodnotu `True` v momentech začátku zvýšení arousalu, všude jinde má hodnotu `False`. 

* `arousal_is_end`: proměnná typu `bool` nabývající hodnotu `True` v momentech poklesu arousalu na konci performance emocí, všude jinde má hodnotu `False`. 

* `arousal_is_high`: proměnná typu `bool` nabývající hodnotu `True` ve všech momentech, při nichž je hodnota arousalu vyšší nebo rovná 95%. 

* `arousal_is_low`: proměnná typu `bool` nabývající hodnotu `True` ve všech momentech, při nichž je hodnota arousalu nižší nebo rovná 5%.

* `arousal_activity_mean_numeric`: proměnná typu `float32`, vyjadřující průměrnou hodnotu arousalu v každém úseku performance. Hodnota je vypočítána jako aritmetický průměr hodnot arousalů v daném úseku.   

* `arousal_activity_mean_verbal`: verbální ekvivalent proměnné `arousal_activity_mean_numeric` nabývající hodnotu `strong` v době, kdy je průměrná hodnota `arousal_activity_mean_numeric` vyšší než 50% a hodnotu `weak` všude jinde.

* `arousal_activity_groupmean_numeric`: proměnná typu `float32`, vyjadřující skupinovou průměrnou hodnotu arousalu v každém úseku performance (jde tedy o průměr průměrů). Hodnota je vypočítána jako (skupinová) průměrná hodnota aritmetických průměrů hodnot arousalů v daném úseku.   

* `arousal_activity_groupmean_verbal`: verbální ekvivalent proměnné `arousal_activity_groupmean_numeric` nabývající hodnotu `strong` v době, kdy je průměrná hodnota `arousal_activity_groupmean_numeric` vyšší než 50% a hodnotu `weak` všude jinde.

* `valence_activity_mean_numeric`: proměnná typu `float32`, vyjadřující průměrnou hodnotu valence v každém úseku performance. Hodnota je vypočítána jako aritmetický průměr hodnot valence v daném úseku.   

* `valence_activity_mean_verbal`: verbální ekvivalent proměnné `valence_activity_mean_numeric` nabývající hodnotu `strong` v době, kdy je průměrná hodnota `valence_activity_mean_numeric` vyšší než 50% a hodnotu `weak` všude jinde.

* `valence_activity_groupmean_numeric`: proměnná typu `float32`, vyjadřující skupinovou průměrnou hodnotu valence v každém úseku performance (jde tedy o průměr průměrů). Hodnota je vypočítána jako (skupinová) průměrná hodnota aritmetických průměrů hodnot valencí v daném úseku.   

* `valence_activity_groupmean_verbal`: verbální ekvivalent proměnné `valence_activity_groupmean_numeric` nabývající hodnotu `strong` v době, kdy je průměrná hodnota `valence_activity_groupmean_numeric` vyšší než 50% a hodnotu `weak` všude jinde.

* `hr_smooth_activity_mean`: průměrná hodnota srdeční frekvence v každém úseku performance. Proměnná nabývá hodnotu typu `int` vyjadřující počet úderů srdce za minutu, BPM.

* `acc_activity_amount`: celková míra lineárního zrychlení v každém úseku performance. Proměnná nabývá hodnotu typu `float32` a vyjadřuje množství pohybu v jednotkách gravitačního zrychlení, tj. v g.

* `acc_total_amount`: celková míra lineárního zrychlení během celé performance. Proměnná nabývá hodnotu typu `float32` a vyjadřuje množství pohybu v jednotkách gravitačního zrychlení, tj. v g.

* `gyro_activity_amount`: celková míra úhlového zrychlení v každém úseku performance. Proměnná nabývá hodnotu typu `float32` a vyjadřuje množství pohybu v jednotkách úhlového zrychlení, tj. v °/s.

* `gyro_total_amount`: celková míra úhlového zrychlení během celé performance. Proměnná nabývá hodnotu typu `float32` a vyjadřuje množství pohybu v jednotkách úhlového zrychlení, tj. v °/s.

* `hr_activity_correlation`: míra korelace mezi srdeční frekvencí performera a jeho recipienta v každém úseku performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `hr_total_correlation`: míra korelace mezi srdeční frekvencí performera a jeho recipienta během celé performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `temp_hand_activity_correlation`: míra korelace mezi teplotou prstu performera a jeho recipienta v každém úseku performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `temp_hand_total_correlation`: míra korelace mezi teplotou prstu performera a jeho recipienta během celé performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `temp_head_activity_correlation`: míra korelace mezi teplotou čela performera a jeho recipienta v každém úseku performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `temp_head_total_correlation`: míra korelace mezi teplotou čela performera a jeho recipienta během celé performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `temp_ear_activity_correlation`: míra korelace mezi teplotou v oblasti mezi uchem a spánkovou oblastí hlavy performera a jeho recipienta v každém úseku performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `temp_ear_total_correlation`: míra korelace mezi teplotou v oblasti mezi uchem a spánkovou oblastí hlavy performera a jeho recipienta během celé performance. Parametr nabývá hodnoty v rozsahu <0,1> ve formátu `int`.

* `eeg_af7_alpha_activity_energy`, `eeg_af8_alpha_activity_energy`, `eeg_tp9_alpha_activity_energy` a `eeg_tp10_alpha_activity_energy`: energie v pásmu alfa pro oblast mozku určenou příslušnou elektrodou (AF7, AF8, TP9, TP10) v každém úseku performance. Parametr má formát `float` a jednotku [V^2/Hz].

* `eeg_af7_alpha_total_energy`, `eeg_af8_alpha_total_energy`, `eeg_tp9_alpha_total_energy` a `eeg_tp10_alpha_total_energy`: energie v pásmu alfa pro oblast mozku určenou příslušnou elektrodou (AF7, AF8, TP9, TP10) v celé performanci. Parametr má formát `float` a jednotku [V^2/Hz].

* `eeg_af7_beta_activity_energy`, `eeg_af8_beta_activity_energy`, `eeg_tp9_beta_activity_energy` a `eeg_tp10_beta_activity_energy`: energie v pásmu beta pro oblast mozku určenou příslušnou elektrodou (AF7, AF8, TP9, TP10) v každém úseku performance. Parametr má formát `float` a jednotku [V^2/Hz].

* `eeg_af7_beta_total_energy`, `eeg_af8_beta_total_energy`, `eeg_tp9_beta_total_energy` a `eeg_tp10_beta_total_energy`: energie v pásmu beta pro oblast mozku určenou příslušnou elektrodou (AF7, AF8, TP9, TP10) v celé performanci. Parametr má formát `float` a jednotku [V^2/Hz].
 
# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.



