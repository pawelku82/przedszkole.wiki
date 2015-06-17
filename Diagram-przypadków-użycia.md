Diagram przypadków użycia dostępny jest [TUTAJ](https://drive.google.com/open?id=0B5UGEDe6xTmwbGVhSldLVUUyTlE&authuser=0).  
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
    + wszystkie czynności wymagają wcześniejszego zalogowania
* **Intendent**
    + Ustala posiłki dla każdego dziecka na dany miesiąc
        - dziecko może jeść śniadanie, obiad lub podwieczorek
        - możliwe są dowolne konfiguracje posiłków
        - ustalenie posiłków wymaga naliczenia miesięcznych opłat
    + Akceptuje listę posiłków dla dzieci w danym dniu
        - lista jest generowana automatycznie po sprawdzeniu obecności przez nauczyciela
            - Opcjonalnie intendent ma możliwość modyfikacji listy posiłków dla poszczególnych dzieci w danym dniu
    + składa zamówienia (zakupy)
        - mogą być zrealizowane za pomocą maila
        - opcjonalnie może zażądać faktury
    + wszystkie czynności są możliwe po wcześniejszym zalogowaniu
* **Kuchnia**
    + Odczytuje liczbę i rodzaj posiłków w danym dniu
        - wymagana jest wcześniejsza akceptacja listy posiłków w danym dniu przez intendenta
    + Dostęp do listy po wcześniejszym zalogowaniu
* **Rodzic-kandydat**
    + Zgłasza dziecko do przedszkola
        - opcjonalnie rodzic może zażądać powiadomienia emailem bądź SMSem
* **Rodzic**
    + Posiada dostęp do skrzynki z powiadomieniami
        - otrzymuje automatyczne powiadomienia:
            * o opłatach
            * o obowiazku szkolnym – przekroczenie 2 tygodni nieobecności dla co najmniej 5-latka
    + Posiada wgląd do opisu dojrzałości szkolnej 5 latka
    + Możliwość edycji listy osoób uprawnionych do odbioru dziecka
    + Ustalenie konfiguracji posiłków na dany miesiąc:
        - śniadanie
        - obiad
        - podwieczorek
    + Posiada wgląd do listy obecności
    + wszystkie czynności są możliwe po wcześniejszym zalogowaniu
