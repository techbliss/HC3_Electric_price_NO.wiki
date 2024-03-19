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
### rigtig strøm pris
Nu skal vi ha rigtig live priser så alt av utstyr og forbruk blir kalkulert rigtig.
<br>
<br>
Under Settings --> General --> Scenes -->Add Scene da lager vi en lua scene.

