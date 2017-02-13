### Materialistettu näkymä
* valmiiksi laskettuja kyselyjä
* yhteenvetotietoa
* automaattinen päivittäminen

### Tietovaraston ylläpito
* uuttaminen = extracting _(extracting scent from a rose)_
* puhdistus, integrointi, lataus, virkistys
* näkymien määrittely, ylläpito
* metatiedon ylläpito
* valvonta ja hallinta

### Tiedon uuttaminen
* Välineitä
  * muuntoväline - _data migration tool_
    * `CTRL+H / Replace All`
  * kuurausväline - _data scrubbing tool_
  * tarkastusväline - _data auditing tool_

### Tiedon virkistäminen
* Määrävälein
  * Yearly / Quarterly / Monthly
  * Weekly / Daily
  * Hourly / Immidiate
* _Data shipping_
  * etätilannevedos
  * triggerit
* _Transaction shipping_
  * lokin perusteella

### Palvelinarkkitehtuurit
* Specialized SQL-Server
  * rank, percentile, mean, mode, median
  * moving average, roll-up, cube
* Relaatiojalostuspalvelin
  * _Relational OLAP / ROLAP server_
  * middleware
  * optimoi, kääntää moniulotteisen kyselyn
* Moniulotteinen jalostuspalvelin _multidimensional OLAP / MOLAP_
  * erityiset tietorakenteet joihin jalostusoperaatiot perustuvat
  * taulukkomalli (harvalla joukolla huono täyttösuhde)
