# TaskHub

TaskHub służy do zarządzania projektami, zadaniami i podzadaniami. Poniższe kroki pozwalają uruchomić API ASP.NET Core i klienta Angular na Windowsie z lokalną bazą SQLite.

## 1. Uruchom API

Przygotuj .NET SDK 10 oraz Node.js 24 z npm. Po sklonowaniu repozytorium otwórz PowerShell w jego głównym katalogu i wykonaj:

```powershell
Set-Location src/Backend/TaskHub.Api
dotnet dev-certs https --trust
dotnet run --launch-profile https --urls https://localhost:44339
```

Zaakceptuj systemową prośbę o zaufanie certyfikatowi, jeśli się pojawi. Port `44339` odpowiada adresowi API zapisanemu w [konfiguracji deweloperskiej klienta](src/Client/taskhub-client/src/config/config.development.json). Przy starcie API tworzy bazę `taskhub.db`, stosuje migracje i zakłada konto administratora, jeśli baza nie zawiera użytkowników. Ustawienia bazy i konta początkowego znajdziesz w [konfiguracji API](src/Backend/TaskHub.Api/appsettings.json).

Pozostaw ten terminal otwarty. Gdy API zacznie nasłuchiwać, możesz sprawdzić je w przeglądarce pod adresem [https://localhost:44339/scalar/v1](https://localhost:44339/scalar/v1).

## 2. Uruchom klienta

Otwórz drugi terminal PowerShell w głównym katalogu repozytorium:

```powershell
Set-Location src/Client/taskhub-client
npm ci
npm start
```

Otwórz [TaskHub na localhost:4200](http://localhost:4200). Jeśli port 4200 jest zajęty lub zarezerwowany, uruchom klienta poleceniem `npm start -- --port 4600` i otwórz [localhost:4600](http://localhost:4600). Konfiguracja CORS API dopuszcza oba adresy.

## 3. Utwórz pierwsze zadanie

1. Na świeżej bazie zaloguj się nazwą użytkownika `admin` i hasłem `admin`. Przy pierwszym logowaniu ustaw własne hasło. Domyślna polityka wymaga co najmniej ośmiu znaków, w tym wielkiej litery, małej litery i cyfry.
2. Otwórz widok projektów, dodaj projekt o nazwie „Pierwszy projekt” i zapisz go.
3. Na pulpicie wybierz dodawanie zadania, wskaż „Pierwszy projekt”, wpisz tytuł i zapisz zadanie.
4. Otwórz widok zadań i odśwież stronę. Odszukaj zapisany tytuł, aby sprawdzić zapis i odczyt przez API.
