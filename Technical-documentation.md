1. Dokumentacja techniczna

1.1. Program działa przy pomocy podanych niżej bibliotek:

• Os - udostępniający interfejs systemu operacyjnego
• Sys - moduł zawierający narzędzia związane z systemem
• Time – dotyczy funkcji związanych z czasem
• PyQt4 – obsługuje interfejs użytkownika
  o QtCore – moduł, który zawiera rdzeń nie dotyczący graficznego interfejsu
•	Pexpect – zwiększa kontrolę i automatyzowanie programów


1.2. Class label_datetime –  utworzona zostaje etykietka wyświetlająca aktualną datę i czas, którą obsługuje moduł ‘Time’.
Funkcja __init__ dotyczy ustawień czcionki wyświetlanego zegara, który jest aktualizowany co sekundę.
Funkcja displaytime zwraca czas zgodny w bieżącą strefą czasową.

1.3. Class Login – utworzony zostaje zaszyfrowany panel logowania.
Funkcja __init__ tworzy okno dialogowe wraz z przyciskiem służącym do zalogowania.
Funkcja handleLogin służy do zaszyfrowania okna dialogowego, do uzyskania dostępu wymagana jest znajomość loginu i hasła (w przypadku błędnych danych wyświetla się błąd).

1.4. Class settingWindow powiązana jest z funkcją handle login, która udostępnia panel narzędzi użytkownikom znającym login i hasło.
Funkcja __init__ tworzy przyciski umożliwiające zmianę rozdzielczości streamu oraz jego zablokowania przesyłania. Umożliwia również wyświetlenie terminalu w oknie narzędzi z którego można wysyłać zdalnie zapytania do serwera.
Funkcja startProcess umożliwia uruchomienie programów zewnętrznych, które umożliwiają działanie aplikacji (w tym przypadku program ‘VLC’- odtwarzacz multimedialny wyświetlający stream).
Funkcja clientConnect przypisuje adres IP należący do Raspberry PI oraz służy do łączenia się z klientem obsługującym stream.
Funkcja killConnect wykorzystuje bibliotekę pexpect w celu wyłączenia połączenia streamu z klientem.

1.5. Class app_info służy przekazania informacji o aplikacji. 
Funkcja __init__ odpowiada za wyświetlanie tekstu i obrazu oraz ustawianie go w odpowiedniej pozycji.
Funkcja aboutUs udostępnia informacje o twórcach w polu ‘About us’.
Funkcja aboutApp udostępnia informacje o założeniach aplikacji w polu ‘About application’.
Funkcja license udostępnia informacje dotyczące licencji na podstawie której działa program.
	
1.6. Class mainWindow dotyczy głównego okna aplikacji. Edytowane zostaje środowisko aplikacji.
Funkcja __init__ dotyczy głównego okna aplikacji .
Funkcja initUI tworzy pasek menu (zawierający przyciski otworzenia streamu, nowego pliku tekstowego,  zapisania notatnika, okna narzędzi) oraz zarządza ustawieniami paska narzędzi. Nadaje funkcjonalność przyciskom w menu oraz wygląd okna głównego. Stworzony zostaje notatnik dla użytkownika. Dodane zostają przyciski otworzenia, zapisania, utworzenia nowego, zamknięcia oraz wyczyszczenia notatnika. Dołączony zostaje zegar do paska.
Funkcja on_closeButton, aboutUsInfo, aboutAppInfo, licenseInfo, on_clearButton, on_pushSettings, on_pushSave, on_pushStream nadają właściwości przyciskom.
Funkcja timer zapewnia wyświetlanie zegara.
Funkcja newFile umożliwia utworzenie nowego pliku tekstowego.
Funkcja saveFile umożliwia zapisanie pliku tekstowego.
Funkcja openFile umożliwia otworzenie pliku tekstowego.
Funkcja main zarządza głównymi ustawieniami aplikacji.
