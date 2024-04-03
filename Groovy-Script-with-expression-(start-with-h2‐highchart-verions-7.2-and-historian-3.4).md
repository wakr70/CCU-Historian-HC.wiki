Please following below steps:

1. Create new Data Point with Identifier "SCRIPT", use below script:  (now also possible over H2-HighChart Menü->Script DP anlegen)

```
// *** Benutzerdatenpunkt anlegen V1.0.0 ***

// Für Benutzerdatenpunkte muss immer die Schnittstelle "User" verwendet werden.
createDataPoint("User", "000001:1", "SCRIPT") {

  // Eigenschaften setzen.
  attributes.displayName="Stromzähler Summe"
  attributes.room="CalcRoom"
  attributes.function="CalcFunc"
  attributes.comment="Über Script berechnete Werte"
  
  // Script Feld vorfüllen
  attributes.custom.Script="dataPoint(123).average(hourly())"

  // Messbereich und Einheit setzen.
  attributes.maximum=999999999
  attributes.unit="kWh"
  attributes.minimum=0

  // Folgende Typen sind zulässig: FLOAT, STRING, BOOL, ACTION, ALARM, INTEGER, ENUM
  attributes.type="FLOAT"

  // Bei stetigen Messwerten auf true setzen (z.B. Zähler, Temperatur, Füllstand) und bei
  // unstetigen auf false setzen (z.B. Schalter, Aufzählung). 
  continuous=true

  // Zyklisches Aktualisieren der Meta-Informationen aus der CCU abschalten.
  // Ansonsten werden die obigen Einstellungen irgendwann wieder überschrieben.
  noSynchronization=true
  
  historyDisabled=false
  historyHidden=false
  
}

// *** Skript ***

def createDataPoint(interfaceId, address, identifier, configure) {
  def id=new DataPointIdentifier(interfaceId, address, identifier)
  def dp=database.getDataPoint(id)
  def exists=(dp!=null)
  if (!exists) {
    dp=new DataPoint(id: id)
  }
  configure.delegate=dp
  configure.resolveStrategy=Closure.DELEGATE_ONLY
  configure()
  dp.historyString=(dp.attributes.type=="STRING")
  if (exists) {
    database.updateDataPoint(dp)
    println "Datenpunkt $id wurde aktualisiert."
  } else {
    database.createDataPoint(dp)
    println "Datenpunkt $id wurde neu angelegt."
  }
}
```

2. Test new Script in "Scriptumgebung" 
```
a1=dataPoint(1083).average(hourly()).read(new Date()-7,new Date())
```
Last line should be the variable for the timeserie and you should have similar result like below:
```
2024-03-25 00:00:00.000, 383.52, 2
2024-03-26 00:00:00.000, 383.52, 2
2024-03-27 00:00:00.000, 383.52, 2
2024-03-28 00:00:00.000, 383.52, 2
2024-03-29 00:00:00.000, 383.52, 2
2024-03-30 00:00:00.000, 383.52, 2
```

3. Clear browser cache to get new created Datapoints in the legend

4. SHIFT-Click on the data point in the Legend to get the Line Setting popup:

![Script_line_cust](https://github.com/wakr70/CCU-Historian-HC/assets/47642021/998291e7-5931-4ac7-a55c-4c80cea48ed4)

5. Fill field script and change .read()

.read(new Date()-7,new Date()) should be change to:  .read(BeginDate,EndDate)
* BeginDate will be automatic replaced with the right new Date(unix timestamp) for begin date
* EndDate will be automatic replacte with the right new Date(unix timestamp) for end date

6. leave line setting popug with button "Default" to save script to the historian database in table DATA_POINTS field CUSTOM

This will enable you to use the save script in Favorits and Links

In Version 7.3 the short scripting was added additionaly which implement Historian methode "calculateTimeSeries" and this would work with e.g. below script:
```
dataPoint(123).average(hourly())
```

[Historian -> Skriptausdrücke](https://github.com/mdzio/ccu-historian/wiki/Skriptausdr%C3%BCcke)

[Historian -> Expressions](https://github.com/mdzio/ccu-historian/wiki/Skriptumgebung#expression-ab-v340)

