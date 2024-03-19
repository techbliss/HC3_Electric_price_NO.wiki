## Lage En Lua scene fra Dagens pris app og få rigitg live strømpris 
<br>
<br>
Dagens priser lager Globale varibler og Event som man kan bruke til forskellige ting<br />såsom så lade bilen den billigste time eller skru ned lyset den dyreste time på døgnet.
<br>

### Globale varibler og Event
Variabler finner du under 
<br>
Settings --> General --> Variables


![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/514ed910-0107-4f08-b52b-f20cfab931e4)
<br>
<br>
HighPrice = Hvilken time prisen er høyest Døgn
<br>
<br>
LowestPriceOfDay = Hvilken time prisen er lavest dette døgn
<br>
<br>
Strompris = Strømprisen nu(skifter time for time)
<br>


![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/a46e816d-f834-4529-9ea3-c64748dadd51)
<br>
<br>
Events finner du under 
<br>
Settings --> General --> Variables

![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/159e67df-050e-4cff-bc0e-564b5e43d97c)
<br>
<br>
### Lage Lua scene til å tenne eller slukke greier eller andet som Switches lys etc.
Under Settings --> General --> Scenes -->Add Scene da lager vi en Block scene.(velg others og default romm hvis det ikke passer på ditt setup)
<br>

I høyre side trykker du under Panel Global deretter drar Variables over i "IF anything of this is true."
<br>
Der vælger du LowPrice eller Highprice alt etter hva man vil, i dette tilfelle vil jeg sende en mail til meg selv når prisen er høy.<br />
Og hver gang prisen er høyest sender den en mail.
<br>
Trykk save og sikre at Scene er slått på , man kan teste ved at trykke på trekanten

![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/9588ce06-3f81-42a5-b889-ad6ad4b0e5a6)
<br>
<br>
### sanntids strøm pris
Nu skal vi ha rigtig live priser så alt av utstyr og forbruk blir kalkulert rigtig og man kan se sitt forbruk rigtig.
<br>
<br>
Under Settings --> General --> Scenes -->Add Scene da lager vi en lua scene.
<br>
<br>
Der har vi 2 vinduer DECLARATIONS (Conditions/Triggers) og Actions
<br>
<br>
Under DECLARATIONS som er hva trigger og hvor lang tid i denne scene lager vi at den henter prisen hvert 60 sekund som er minste tid man kan ta.
<br>
Vi bruker koden 
<br>
```
{
  conditions = { {
      isTrigger = true,
      operator = "matchInterval",
      property = "cron",
      type = "date",
      value = {
        date = { "*", "*", "*", "*", "*", "*" },
        interval = 60
      }
    } },
  operator = "all"
}
``` 
<br>
<br>
I Actions vinduet hvor vi henter våre Globale Varibles som ha sanntids spot prisen taster vi.
<br>

```
local TariffGETdata = api.get("/energy/billing/tariff") --Få gjeldene tariff data fra fibaro HC3
print(type(TariffGETdata))
Gettimepris = hub.getGlobalVariable("Strompris") -- Få time prisen fra DAgens priser app
Strompris = string.format("%.2f", Gettimepris) -- Avreunde til 2 desimaler
LivePris = tonumber(Strompris) --konverter avrundet tal til desimaler
print(LivePris)
TariffGETdata.rate = LivePris
local responsData, status = api.put("/energy/billing/tariff", TariffGETdata) --laste live pris opp til Hc3C 
print("ResponsData:", json.encode(responsData)) 
print("Status:", status)  --Få staus kode, kode 204 er = succes
```

<br>
<br>
Deretter trykker vi save and run action, og slider scene på opp i høyre hjørne.
<br>
Der etter trykker vi på iconet nede i venstre hjørne for å hive opp debug consolen og venter 1 minut for å se om vi for status 204 som betyder succes.


![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/8b2ac88e-a2ca-41c1-ad67-9e5c50243c18)

### Sjekke Tariffen

![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/9efbf08c-a3ff-4ba9-9ea8-fc45a718b691)

![image](https://github.com/techbliss/HC3_Electric_price_NO/assets/3592375/bf310d6e-0481-4986-8e93-5abe3d76d244)



