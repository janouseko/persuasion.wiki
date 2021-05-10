# Význam
Modul pro vykreslení časových průběhů vypočítaných parametrů `show_results.py`.

# Použití
Modul `show_results.py` vykresluje vypočítané parametry z databáze ve formě jejich časových průběhů. Grafy jsou vykreslovány tak, aby bylo možné porovnat průběhy pro každou z dvojic performer - recipient a současně aby bylo možné porovnat i vzájemné rozdíly v performanci a recipienci jednotlivých aktérů persvazivní komunikace. 

# Vstup
Vstupem modulu je pracovní databáze, vytvořená předchozími moduly. Z jejích dat modul vykresluje časové průběhy parametrů, sloužících pro odhad persvaze. 

# Výstup
Výstupem modulu je sada grafů ilustrujících průběhy biosignálů, signálů a časové řady vypočítaných parametrů pro dvojice performerů a jejich recipientů. Každý z grafů je optimalizován svým rozsahem hodnot tak, aby byl signál čitelný, tj. aby zaplňoval celý jemu vymezený prostor. (Průběhy je tedy třeba číst s respektem k jejím rozsahům na vertikální ose.) 

Sada grafů je vypsána jedním způsobem:
* v output.pdf souboru pracovního adresáře, každá strana odpovídá jednomu parametru, počet grafů na straně odpovídá počtu zúčastněných dvojic performerů a recipientů. 