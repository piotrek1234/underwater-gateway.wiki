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
O|wyjście mocy|`(S,O,nr,stan)`|`(G,O,nr)`|`(R,O,nr,stan)` 
P|ciśnienie|-|`(G,P)`|`(R,P,wartość)`
T|temperatura|-|`(G,T)`|`(R,T,wartość)`
S|tryb pracy|`(S,S,m,tryb)`|`(G,S,m)`|`(R,S,m,tryb)`
S|reset sterownika|`(S,S,c,r)`|-|`(R,S,c,r)`
S|zerowanie osi|`(S,S,c,z)`|-|`(R,S,c,z)`
S|status sterownika|-|`(G,S,s)`|`(R,S,s,status)`
S|uptime|-|`(G,S,t)`|`(R,S,t,uptime w sekundach)`

Odpowiedzi
---
Serwer odpowiada w formacie `(R,cośtam)`. Jeśli wystąpi błąd, to odpowiedź jest typu `(E,treść błędu)`. Handler `S` będzie mocno specyficzny i będzie się jeszcze ostro zmieniał.