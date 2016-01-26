# Robot "MasterOfDisaster"
### Autorzy:
* Karol Niedzielewski
* Daniel Giełdowski

## 1. Konstrukcja:
Robot został wykonany całkowicie i wyłącznie z części wyprodukowanych przez firmę Lego®.
Wykorzystane elementy z zestawu Mindstorms EV3:  
1. Kostka EV3 z systemem operacyjnym Linux EV3dev*,  
2. 2x duży serwomechanizm,  
3. Czujnik kolorów,  
4. Czujnik laserowy,  
5. Czujnik światła (z zestawu NXT).  
Konstrukcja została wykonana tak, aby robot był stabilny i wytrzymały. Stabilność zapewniają trzy punkty podparcia (2x koła i kulka sferyczna z przodu). Najcięższym elementem konstrukcji jest sterownik EV3, gdyż zawiera on 6 akumulatorów Li-On. Z tego względu został on umieszczony możliwie blisko środka osi obrotu i pochylony o ok. 45 st. do przodu, co zmniejszyło jego moment bezwładności i poprawiło jego stabilność dynamiczną.  
Robot ma napęd różnicowy. Zdecydowaliśmy się wykorzystać koła o małej średnicy, gdyż umożliwiło nam to większą precyzję sterowania prędkością ruchu liniowego i obrotowego.  
Czujniki zostały zamontowane z przodu na wysokości kulki sferycznej. Montaż czujników światła i kolorów bezpośrednio do elementu mocującego kulkę umożliwia zachowanie stałej ich odległości od podłoża co pomaga zachować względną stabilność odczytów. Rozstaw czujników wynosi 4 cm i są zamontowane na wysokości 1 cm na podłożem.  
Wykorzystaliśmy czujnik podczerwieni, gdyż wykazuje on większa precyzje pomiarów od sonaru.  

***

Zdjęcia:![Przód](https://github.com/Dangield/WR-Photos/blob/master/DSC02043.JPG)
![Lewa strona](https://github.com/Dangield/WR-Photos/blob/master/DSC02044.JPG)
![Tył](https://github.com/Dangield/WR-Photos/blob/master/DSC02045.JPG)
![Prawa strona](https://github.com/Dangield/WR-Photos/blob/master/DSC02046.JPG)

***

## 2. Algorytm:
### Schemat blokowy:

***
![Schemat blokowy](https://github.com/Dangield/WR-Photos/blob/master/Follow%20the%20line%20-%20New%20Page.png)

***

### Pomiar:
Najpierw pobierana jest wartość z czujnika podczerwieni. Jeżeli wartość ta jest mniejsza od 7 uruchamiany jest algorytm omijania przeszkody. W innym wypadku pobierane są wartości dla kolejno: czujnika kolorów, czujnika światła. Ze względu na bardzo duże różnice w wartościach odczytów między tymi czujnikami oraz na wygodę w implementacji algorytmu PID zdecydowaliśmy się znormalizować funkcją liniową wartości uzyskiwane z czujnika światła tak, aby wartości te były możliwie bliskie wartościom z czujnika kolorów. Współczynniki tej aproksymacji uzyskujemy dzięki funkcji calculate(), która jest opisana w dalszej części dokumentacji.
### Algorytm PID:
Zdecydowaliśmy się na wykorzystanie klasycznego algorytmu sterowania PID, którego współczynniki zostały dobrane metodą prób i błędów. Wartość błędu obliczana jest na podstawie różnicy wartości między obecnym odczytem a wartością odczytów dla obszaru białego i jest później wykorzystywana w obliczeniu wartości korekcji. Obliczona wartość korekcji jest uwzględniana w ustawianiu wartości wypełnienia PWM serwomechanizmów.
### Algorytm omijania przeszkód:
Ze względu na stałe i znane wymiary przeszkody omijamy ją ustawiając czas przejazdu robota w danych kierunkach. Uzyskane efekty są zadowalające.
### Calculate():
Funkcja ta pobiera po dziesięć próbek dla obszarów białych i czarnych i na ich podstawie oblicza współczynniki funkcji liniowej. Wyniki są wyświetlane na monitorze i należy je samodzielnie wpisać do kodu programu(zmienne a1, a2, b). Funkcja te powinna być wykorzystywana tylko przy pierwszym uruchomieniu robota lub gdy zachowanie robota wskazuje na złą kalibracje czujników.
### Algorytm zabezpieczający:
Jeżeli wartość błędu przekroczy pewną wartość uruchamiany jest algorytm zabezpieczający przed wypadnięciem robota z trasy, który obraca robota w kierunku, w którym znajduje się linia, aż czujnik, będący po przeciwległej stronie robota niż jego obrót, najedzie na linię. W tym momencie następuje powrót do normalnego algorytmu.

## Rezultaty:
Robot pokonuje trasę wydajnie i bezbłędnie. Nie oscyluje na prostych ani na zakrętach ani na łukach. Na zawodach robot zajął drugie miejsce z czasem 19 sekund.

***
Film:[MasterOfDisaster](https://youtu.be/IJOYPBXVobk)

***


## Podsumowanie:
Zmiana kół na duże powodowała spadek stabilności naszego robota, dlatego zrezygnowaliśmy z ich implementacji. Próby zwiększenia prędkości kończyły się wypadaniem robota z trasy. Powodem tego były zbyt wolne odczyty wartości z czujników. Po przetestowaniu różnych alternatywnych rozwiązań jak m.in. te w/w i alternatywnych algorytmów, stwierdzamy, że robot z taką konstrukcją i oprogramowaniem najlepiej spełnia postawione przed nim zadania.
***

*Więcej informacji na stronie: http://www.ev3dev.org/
