# Dokumentacja Robota "MasterOfDisaster"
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
Czujniki zostały zamontowane z przodu na wysokości kulki sferycznej. Montaż czujników światła i kolorów bezpośrednio do elementu mocującego kulkę umożliwia zachowanie stałej ich odległości od podłoża co pomaga zachować względną stabilność odczytów. (dodać odległość miedzy czujnikami i wysokosc montażu).  
Wykorzystaliśmy czujnik podczerwieni, gdyż wykazuje on większa precyzje pomiarów od sonaru.  
Zdjęcia:

## 2. Algorytm:
Zdecydowaliśmy się na wykorzystanie klasycznego algorytmu sterowania PID, którego współczynniki zostały dobrane metodą prób i błędów. Wartość błędu obliczana jest na podstawie różnicy wartości
### Pomiar:
### Licznie wartości k


***

*Więcej informacji na stronie: http://www.ev3dev.org/