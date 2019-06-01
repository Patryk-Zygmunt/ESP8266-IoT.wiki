```
GET /scheduler //pobiera akcje 
REsponse:[{
date : new Date(),
 pin: 12,
 thing : "gate"
},
{
date : new Date(),
 pin: 12,
 thing : "gate"
}]

POST /scheduler   //zaplanowana akcja
{
 date : new Date(),
 pin: 12,
 thing : "gate"
}
Response: t samo co GET /scheduler
POST /action //akcja do wykonania teraz
{
 pin: 12,
 thing : "gate"
}
Response: status

```