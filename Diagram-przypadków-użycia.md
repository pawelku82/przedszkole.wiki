Diagram przypadków użycia dostępny jest [TUTAJ]().  
Opis aktorów:  
* **Nauczyciel**:
    + posiada dostęp do wirtualnego dziennika, który umożliwia mu:
        - opisanie dnia
        - sprawdzenie obecności
        - wpisanie tematu
        - automatyczne obliczenie frekwencji
        - dostęp tylko do tych grup, do których jest przypisany
        - dostęp wymaga wcześniejszego zalogowania
    + posiada wgląd do harmonogramu pracy
        - jest to tygodniowy plan pracy rozpisany dla każdego nauczyciela
        - przedstawia w jakich godzinach dany nauczyciel jest w danej grupie
        - dostęp wymaga wcześniejszego zalogowania
    + posiada wgląd do swoich zajęć dodatkowych
        - możliwość zgłaszania zajęć dodatkowych
        - zgłoszenia wymagają akceptacji durektora
        - jako opcja nauczyciel może mieć możliwość korespondowania z rodzicami dzieci zapisanymi na zajęcia dodatkowe
        - posiada wgląd do listy dzieci zapisanych na zajęcia (z możliwością modyfikacji listy)
        - dostęp wymaga wcześniejszego zalogowania
* **Wychowawca**
    + wychowawca posiada te same uprawnienia co nauczyciel
    + posiada możliwość kontaktowania się z rodzicami z grupy, której jest wychowawcą
        - koresponduje z rodzicami wysyłając powiadomienia do specjalnej skrzynki przypisanej do rodzica
             * jako opcja dodatkowo wysyłany jest email
        - ustala terminy zebrań z rodzicam
        - dostęp wymaga wcześniejszego zalogowania
    + tworzenie planów pracy miesięcznej
        - wymagają akceptacji dyrekcji po utworzeniu
        - dostęp wymaga wcześniejszego zalogowania
* **Dyrektor**
    + posiada te same uprawnienia co nauczyciel
    + nie może być wchowawcą gruoy
    + zwalnia pracownika
    + przyjmuje pracownika
    + ustala harmonogram pracy
    + przyjmuje dziecko do przedszkola
    + wypisuje dziecko z przedszkola
    + Tworzy grupy
    + wszystkie czynności wymagają wcześniejszego zalogowania

* **Rodzic**
    + Posiada dostęp do skrzynki z powiadomieniami
        - otrzymuje automatyczne powiadomienia:
            * o opłatach
            * o obowiazku szkolnym – przekroczenie 2 tygodni nieobecności dla co najmniej 5-latka
    + Posiada wgląd do opisu dojrzałości szkolnej 5 latka
    + Możliwość edycji listy osoób uprawnionych do odbioru dziecka
    + Posiada wgląd do listy obecności
    + wszystkie czynności są możliwe po wcześniejszym zalogowaniu
