# Význam
Modul chování rozšiřuje pracovní databázi o výsledky subjektivního hodnocení performačního aktu jeho performery. 

# Použití
Tento modul inkorporuje odpovědi dotazníkových šetření performerů do strukturované pracovní databáze. Jeho účelem je jednak přiřadit odpovědi ke korektnímu identifikátoru performera a jednak redukovat jejich textovou podobu do strojově zpracovatelného parametru. Pro tento účel je využita redukce odpovědí do tří datových typů: 
* * `int`, umožňující přiřadit míru příslušnosti vyjádření ke škále 1 - 10 bodů (1 = nejméně, 10 = nejvíce), 
* * `bool`, vyhovující otázkám typu ano/ne,
* * `string` k textovým odpovědím. 