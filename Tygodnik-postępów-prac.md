# Postępy Prac

## 16.03.16r

Zapoznanie się z platformą mobilną Powerbot. Sprecyzowanie tematu projektu, odział pracy oraz ustalenia kamieni milowych. W ramach projektu zdecydowaliśmy się na używanie narzędzi takich jak:
* github
* overleaf
* slack

## 23.03.16r
Brak zajęć w laboratorium 06 ze względu na zamianę dnia (czwartek TP)


## 30.03.16r
Rozkręcenie głowy robota społecznego Samuel. Zapoznanie z budową wewnętrzną oraz peryferiami. Na potrzeby sterowania serwomechanizmami wymontowaliśmy serwo DYNAMIXEL wraz z przejściówką na RS-485. Serwo zostało podłączone pod nod'a ROS'a w celu obserwacji charakterystyk oraz możliwych wychyleń.

## 6.04.16r
Brak zajęc laboratoryjnych ze względu na wykład naukowy pt "Control issues in embedded systems" Prof. Pedro Albertos'a

## 13.04.16r
Podłączenie kamery z głowy robota społecznego Samuel do komputera stacjonarnego. Jedna z kamer ( prawe oko) działa poprawnie i możliwe jest przesyłanie danych za pomocą komputera stacjonarnego umieszczonego w Powerbocie jak i bezpośrednio przez połączenie USB to komputera przenośnego. 

## 20.04.16r
Na zajęciach dyskutowaliśmy na temat sterowania robotem za pomocą systemu wizyjnego. Doszliśmy do wniosku, że platforma mobilna Powerbot będzie wykonywała polecenia zawarte w QR- code. Na podstawie odczytanych znaków będzie wykonywała odpowiednie skręty i zmiany w trajektorii ruchu.

## 27.04.16r
Obsługa Node'a odpowiadającego za pobieranie danych z serw DYNAMIXEL w celu sterowania głową robota społecznego Samuel. Wykonanie odpowiedniej przejściówki pozwalającej zasilać wcześniej wymieniony serwomechanizm.

## 04.05
Wykres Gantta obejmował połączenie platformy mobilnej Powerbot wraz z robotem społecznym Samuel lecz ze względu na brak przetwornicy skupiliśmy się na uruchomieniu kamery znajdującej się w prawym oku robota. Używając programu mplayer oraz idea_stream_openCv wyświetlamy obraz z kamery na terminalu w postaci obrazu (lub mapy bitowej).

## 11.05.16r
Praca nad detekcją QR- code oraz ich rozpoznawania przy użyciu kamery podłączonej do platformy mobilnej Powerbot. Pisanie skryptu w języku Python w celu zadawania zmian w poruszaniu się.
