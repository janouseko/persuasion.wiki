# Význam
Modul experimentu `incorporate_description` slouží k rozšíření databáze o informace týkající se cíle, návrhu a designu experimentu.

# Použití
Volitelný modul experimentu umožňuje k zaznamenaným datům přidat informaci o cíli, datu, místu a designu experimentu, včetně libovolných dalších poznámek ve formátu `string`. Použití modulu není softwarem požadováno, je však vhodné jej přesto využít kvůli integraci informací přímo do pracovní databáze. 

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem přístrojů. Informace o experimentu jsou přidány formou `string` řetězců bez omezení alokace paměti na počet znaků. Výčet informací není uzavřenou množinou. Mezi využívané informace patří:

`aim`: definující cíl experimentu.

`date`: definující datum experimentu.

`place`: definující prostory experimentu (laboratoře, workshop, jevištní scéna, atd.)

`setup`: definující design experimentu, jeho harmonogram, identifikační kódy performerů a recipientů, typy pefrormativních úkonů, měřené biosignály, atd. 

`note`: definující libovolnou další poznámku. 

# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.