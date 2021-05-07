# Význam
Modul chování rozšiřuje pracovní databázi o výsledky subjektivního hodnocení performačního aktu jeho performery. 

# Použití
Tento modul inkorporuje odpovědi dotazníkových šetření performerů do strukturované pracovní databáze. Jeho účelem je jednak přiřadit odpovědi ke korektnímu identifikátoru performera a jednak redukovat jejich textovou podobu do strojově zpracovatelného parametru. Pro tento účel je využita redukce odpovědí do tří datových typů: 
* `int`, umožňující přiřadit míru příslušnosti vyjádření ke škále 1 - 10 bodů (1 = nejméně, 10 = nejvíce), 
* `bool`, vyhovující otázkám typu ano/ne,
* `string` k textovým odpovědím. 

# Vstupy
Vstupem je strukturovaná databáze vytvořená předchozím modulem signálů. Do strukturované databáze jsou následně v sekci `behaviour` přidány následující parametry:

* `state`: mentální úsilí probanda v daném okamžiku, parametr může nabývat hodnot `active`, `passive` a `ready` ve formátu `string`.

* `performative_capacity_selfevaluation`: subjektivní hodnocení vlastních performativních schopností (dlouhodobé, generické - nikoliv přímo během experimentu), parametr může nabývat hodnot v intervalu `0` až `10` ve formátu `int`. 

* `performation_quality_selfevaluation`: subjektivní hodnocení kvality performance během konkrétního experimentu, parametr může nabývat hodnot v intervalu `0` až `10` ve formátu `int`.

* `performation_persuasion_selfevaluation`: subjektivní hodnocení persvazivnosti performance během konkrétního experimentu, parametr může nabývat hodnot `True` nebo `False` (případně `NaN` pro situace, které performer neumí posoudit) ve formátu `bool`.

* `most_persuasion_segment_selfevaluation`: subjektivní hodnocení nejvíce persvazivního momentu performance. Parametr je pointerem, ukazujícím na čas výskytu tohoto momentu. Pointer na příslušný čas ukazuje ve formě pořadí vzorku (tj. zahrnuje vzorkovací frekvenci) a je vyjádřen číslem ve formátu `int`. 

* `less_persuasion_segment_selfevaluation`: to samé pro nejméně persvazivní moment.

* `hardest segment`: to samé pro nejobtížnější moment.

* `easiest segment`: to samé pro nejlehčí moment.

* `pleasant segment`: to samé pro nejpříjemnější moment.

* `unpleasant segment`: to samé pro nejnepříjemnější moment.

* `is_pause_performation_dialoque`: subjektivní hodnocení existence vazby mezi performerem a recipientem během období komunikačního klidu. Parametr formátu `bool` nabývá hodnot `True` v případě, že performer indikoval zachování vazby i v době, kdy neperformoval či performoval neutrální emoci, v opačném případě nabývá hodnoty `False`. 

* `is_recipient_feedback`: vyjadřuje, zda performer reagoval během peformance na svého recipienta (`True`) nebo nikoliv (`False`).

* `is_recipient_respiratory_feedback`: vyjadřuje, zda se během performance soustředil performer na recipientův dech. Pokud ano, pak parametr nabývá hodnoty `True`, jinak `False`. 




