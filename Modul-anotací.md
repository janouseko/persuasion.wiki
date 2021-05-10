# Význam
Modul anotací `incorporate_annotation.py` rozšiřuje pracovní databázi o anotaci biosignálů ve všech fázích experimentů. 

# Použití
Ke strukturované pracovní databázi jsou dodány anotační data, popisující činnost performerů a recipientů v konkrétních úsecích. Anotační data také obsahují binární kvantifikátor persvazivnosti performance, derivovaný ze subjektivního hodnocení performerů formou dotazníkového šetření. 

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem biosignálů. Anotační data jsou přidány formou textových řetězců ve formátu `string` s alokací paměti pro 12 znaků. Anotační data pro binární kvantifikátor persvazivnosti performance jsou přidány formu binárního označení ve formátu `bool`. 

Parametr `is_persuasion` nabývá hodnoty `True`/`False`/`NaN`, kde `True` označuje přítomnost persvaze, `False` označuje její nepřítomnost a `NaN` vyjadřuje, že pro daný úsek perforamtivního působení není možné o persvazivnosti rozhodnout. 

Parametr `emotion` nabývá hodnot `neutral` pro úseky, v nichž performer performativně nepůsobil nebo peformoval neutrální emoci, `anger` označuje agresivní emoci, `peace` označuje uklidňující emoci, `waggishness` označuje rozpustilou emoci. Hodnoty parametru `emotion` reflektují performativní zadání a mohou být proto při využití softwaru pro  analýzu vlastních naměřených dat upraveny (spolu s alokací paměti `string` řetězce).  

# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.

