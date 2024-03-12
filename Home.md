# Czym jest BrokenStats?

BrokenStats to aplikacja desktopowa dla graczy gry MMO RPG umożliwiająca zbieranie i analizę statystyk związanych z grą. Aplikacja została zaprojektowana w celu dostarczenia użytkownikom kompleksowych informacji dotyczących ich rozgrywki oraz umożliwienia śledzenia postępów. Dzięki funkcjom takim jak zbieranie danych w czasie rzeczywistym, generowanie podsumowań sesji i analiza statystyk, użytkownicy mogą zoptymalizować swoją strategię i osiągać lepsze wyniki w grze.
![976fb3c11dfd4115a267b6efc9c355be](https://github.com/Stalk0n/BrokenStats/assets/114753995/2dfd94df-8bd8-4402-8cc2-105f3ad49b8f)

Skład osobowy:
- Chlebicz Michał
- Cyniak Aleksander
- Majewski Adrian

# Założenia aplikacji:
 

# 1. Sniffer:
 BrokenStats wykorzystuje sniffer do zbierania pakietów sieciowych i na jego podstawie odczytuje dane z gry.

  

# 2. Odfiltrowanie istotnych danych:
 Aplikacja odfiltrowuje i identyfikuje istotne dane zawarte w zebranych pakietach, takie jak informacje dotyczące walk, zdobytego doświadczenia, złota, przedmiotów i innych. 

  

# 3. Baza danych:
 BrokenStats posiada bazę danych, w której przechowywane są zebrane informacje, umożliwiając użytkownikom łatwe dostęp do historii swojej rozgrywki. 

  

# 4. Interfejs graficzny:
 Aplikacja oferuje intuicyjny interfejs graficzny, umożliwiający użytkownikom wygodne przeglądanie zebranych danych oraz monitorowanie postępów w czasie rzeczywistym. 

  

# 5. Aktualizacje w czasie rzeczywistym:
 Dane wyświetlane w aplikacji są aktualizowane w czasie rzeczywistym, co pozwala użytkownikom na bieżąco śledzić swój postęp i reagować na zmiany w grze. 

  

# 6. Generowanie podsumowania sesji:
 BrokenStats umożliwia generowanie podsumowań sesji, które zawierają kluczowe informacje dotyczące przebiegu rozgrywki, zdobytych osiągnięć i statystyk. 

  

# 7. Zarządzanie sesjami:
 Użytkownicy mogą łatwo wczytywać, kontynuować i łączyć sesje w celu generowania miesięcznych podsumowań oraz analizy długoterminowej. 

  

# 8. Statystyki:
 Aplikacja zbiera i prezentuje statystyki dotyczące trafień, pozycji w drużynie oraz profesji graczy, co pozwala na lepsze zrozumienie mechaniki gry i taktyk przeciwników.



# Lista pracy:
## 1 Tydzień
 Podjęcie decyzji o temacie i kierunku projektu oraz o składzie osobowym grupy.
## 2 Tydzień
 - Implementacja sniffera, podstawowe UI i projekt bazy danych.
 - Rozbudowa sniffera o filtrowanie pakietów zawierających dane z walk.
## 3 Tydzień
 - Nauka wielowątkowości, rozróżniania pakietów oraz możliwości ich filtracji i obróbki.
 - Podział sniffera na mniejsze podfunkcje.
 - Próba połączenia sniffera z interfejsem graficznym i podstawową bazą danych.
## 4 Tydzień
 - Implementacja wielowątkowości, by sniffer mógł bezproblemowo działać w tle nie zakłócając działania UI. 
 - Rozwój UI.
 - Implementacja właściwej bazy danych oraz rozdzielenie przynajmniej dwóch rodzajów danych do dwóch odrębnych tabel.
## 5 Tydzień
 - Rozpoznanie odpowiednich pakietów i implementacja mechanizmu ich wyłapywania.
 - Sprawdzanie poprawności wprowadzanych danych, rzucanie wyjątków.
 - Dalszy rozwój interfejsu użytkownika.
## 6 Tydzień
 Obróbka pakietów w czasie rzeczywistym i przekazywanie ich danych do bazy, ulepszanie UI pod kątem wygodnego monitorowania procesu.
## 7 Tydzień
 Projektowanie bazy danych do przechowywania zebranych informacji, dalsze doskonalenie UI wizualizującego dane.
## 8 Tydzień
 Dodanie funkcji generowania podsumowania sesji, tworzenie interaktywnego UI umożliwiającego zapis i przeglądanie podsumowań.
## 9 Tydzień
 Implementacja możliwości wczytania i kontynuacji sesji, ulepszanie interfejsu użytkownika dla wygodnego zarządzania sesjami.
## 10 Tydzień
 Rozbudowa funkcji zbierania statystyk, integracja z UI do prezentacji statystyk trafień konkretnych pozycji i profesji w drużynie gracza.
