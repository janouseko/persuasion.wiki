# Význam
Modul analýzy vypočítává přes 40 parametrů biosignálů a signálů, které mohou sloužit pro vyhodnocení persvazivity performance. Těmito parametry rozšiřuje pracovní databázi. 

# Použití
Modul analýzy v sobě obsahuje řadu funkcí pro výpočet deskriptivních parametrů z původních biosignálů i z nich odvozených signálů. Obsahuje rovněž definici spektrálních pásem elektroencefalografického signálu a definice funkcí pro výpočet absolutní energie v těchto pásmech. 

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

* `is_recipient_eyecontact`: stanovuje, zda mezi perforerem a recipientem existoval během performance oční kontakt `True`, nebo ne `False`. 

* `is_performer_respiratory`: určuje, zda se performer soustředil `True` na svůj dech, nebo nesoustředil `False`. 

* `device_disturbing`: stanovuje, zda performera rušila `True` manipulace se záznamovým zařízením pro akvizici arousalu a valence, nebo zda mu ovládání zařízení nečinilo žádné potíže během experimentu a nerušilo jej `False`. 

* `recipient_feedback_form`: je `string` řetězcem popisujícím způsob, jakým performer vnímal recipienta (pokud jej během performance vnímal.) 

* `pause_performation_form`: je `string` řetězcem popisujícím způsob, jakým performer vyjdařoval klid. Vyjadřuje, zda peformer v době performance klidu působil na recipienta zklidňujícím působením, nebo zda v době performance klidu vůbec neperformoval. 

* `respiratory_feedback_reasoning': je `string` řetězec, popisující, jakým způsobem performer na základě vizuálního pozorování hodnotil změny dechového vzorce recipienta. 

* `eye_contact_reasoning`: je to samé pro oční kontakt.

* `persuasion_segment_selfevaluation_reasoning` je `string` řetězec neurčené délky, popisující důvod, proč se performer domnívá, že některá část jeho performance byla nejvíc persvazivní a jiná nejméně persvazivní. 
 
# Výstupy
Pracovní databáze je uložena ve formátu `.pickle` na lokální disk do pracovního adresáře.



