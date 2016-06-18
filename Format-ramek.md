Ramka zaczyna się `(`, kończy `)`, elementy są oddzielone `,`.

Ramki jednoelementowe
---
`(?)` - echo. Serwer odpowiada `(R,alive with <<lista serwisów>>)`, np. `(R,alive with M, A, C)`

Ramki kilkuelementowe *(na bank format się zmieni!)*
---
Ogólny format: `(G,x)`, `(G,x,nr)`, `(S,x,y)`, `(S,x,nr,y)`.
`S` ustawia parametr, `G` odczytuje parametr. `x` oznacza typ parametru.

x|znaczenie|zapisanie wartości|pobranie wartości|odpowiedź serwera
---|---|---|---|---
A|oś manipulatora|`(S,A,nr,wartość)`|`(G,A,nr)`|`(R,A,nr,wartość)`
A|wszystkie osie|`(S,A,*, pierwsza,druga, ...)`|`(G,A,*)`|`(R,A,*, pierwsza,druga, ...)`
A|prędkość osi|`(S,A,s,nr,wartość)`|`(G,A,s,nr)`|(`R,A,S,nr,wartość)`
A|prędkość wszystkich osi|`(S,A,s,*, pierwsza, druga, ..)`|`(G,A,s,*)`|`(R,A,s,*, pierwsza, druga, ..)`
C|kamera|`(G,C,nr)`|`(S,C,nr, szerokość,wysokość, fps,włączona,port)`| `(R,C,nr, szerokość,wysokość, fps,włączona,port)`
C|host streamu z kamery|`(S,C,H,adres ip)` |`(G,C,H)` | `(R,C,H,adres ip)`
C|jakość kompresji (1-100)|`(S,C,Q,jakość)` |`(G,C,Q)` | `(R,C,Q,jakość)`
M|silnik (pędnik)|`(S,M,nr,wartość)`|`(G,M,nr)`|`(R,M,nr,wartość)` 
M|silniki|`(S,M,*, pierwszy,drugi, ..,szósty)`|`(G,M,*)`|`(R,M,*,pierwszy, drugi, ..,szósty)`
M|punkt startowy silników|`(S,M,z,wartość)`|-|`(R,M,z,wartość)`
O|wyjście mocy|`(S,O,nr,stan)`|`(G,O,nr)`|`(R,O,nr,stan)` 
S|tryb pracy|`(S,S,m,tryb)`|`(G,S,m)`|`(R,S,m,tryb)`
S|reset sterownika|`(S,S,c,r)`|-|`(R,S,c,r)`
S|zerowanie osi|`(S,S,c,z)`|-|`(R,S,c,z)`
S|status sterownika|-|`(G,S,s)`|`(R,S,s,status)`
S|uptime|-|`(G,S,t)`|`(R,S,t,uptime w sekundach)`
m|wartość pomiaru|-|`(G,m,typ,numer)`|`(R,m,typ, numer,wartość)`
m|okres pomiarów|`(S,m,dt,czas w ms)`|-|(R,m,dt,czas)`
m|offset pomiaru|`(S,m,o,typ, numer, wartość<double>)`|`(G,m,o,typ,numer)`|`(R,m,o,typ, numer,wartość)`
m|mnożnik pomiaru|`(S,m,m,typ, numer, wartość<double>)`|`(G,m,m,typ,numer)`|`(R,m,m,typ, numer,wartość)`

Pomiary
---
`(G,m,T,nr)` - temperatura; `0` - temperatura Raspberry Pi, `1` - temperatura sondy.
`(G,m,A,nr)` - przechyły; `0` i `1`, nie mam pojęcia który jest w której osi.
`(G,m,P,nr)` - ciśnienie; na razie tylko `0`.

Mnożnik i offset
---
Wartość pomiaru będzie podawana jako `mnożnik`*`pomiar`+`offset`. Domyślnie: `mnożnik=1`, `offset=0`.

Odpowiedzi
---
Serwer odpowiada w formacie `(R,cośtam)`. Jeśli wystąpi błąd, to odpowiedź jest typu `(E,treść błędu)`. Handler `S` będzie mocno specyficzny i będzie się jeszcze ostro zmieniał.