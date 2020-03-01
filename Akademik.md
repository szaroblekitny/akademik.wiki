W akademiku mamy pokoje i kwaterujemy do nich studentów.

Aplikacja pozwala wpisać dane pokoi, studentów, wykonać akcję "zakwateruj" i wyświetlić wynik w postaci listy pokoi z zakwaterowanymi studentami. Kwaterowanie polega na przypisaniu studentów do pokoi i wygenerowaniu rekordów w tabeli przejścia pokoj <-> student, gdzie pole student ma indeks unikalny. Po wygenerowaniu można łatwo listować studentów w pokojach i szukać, w którym pokoju mieszka dany student.

Student jest opisany przez imię, nazwisko i płeć.

Pokój jest opisany przez numer pokoju i liczbę miejsc.

Listę studentów i pokoi jest wczytywana z plików XML i zapisywana w bazie danych. Po takiej operacji można będzie wykonywać na zapisanych danych różne operacje, np. wyżej wspomnianą operację "zakwateruj". Operacja ta generuje raport wynikowy w postaci pliku tekstowego.
