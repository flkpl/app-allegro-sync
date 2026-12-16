# FLK-Analytics — specyfikacja aplikacji Allegro REST API

Dokumentacja techniczna aplikacji zgłoszonej w Allegro REST API przez sprzedawcę sklepu
lokikoki.pl. Aplikacja jest **prywatna**: działa wyłącznie na kontach sprzedawcy należących do
naszej firmy (ten sam NIP) i nie jest udostępniana innym podmiotom.

## 1. Cel

Wewnętrzna analityka sprzedaży w kanale Allegro. Aplikacja raz dziennie **odczytuje** dane
własnego konta sprzedawcy i zapisuje je w firmowej hurtowni danych, gdzie łączymy je
z danymi z systemu sklepu, aby policzyć:

- koszt kanału Allegro (prowizje, opłaty za dostawę, opłaty za wyróżnienia i reklamę) w rozbiciu
  na zamówienia i oferty;
- marżę netto sprzedaży na Allegro;
- zwroty i ich wpływ na wynik;
- skuteczność własnych ofert (odwiedziny, obserwujący, sprzedane sztuki).

Aplikacja **niczego nie zmienia** na koncie: nie wystawia ani nie edytuje ofert, nie obsługuje
zamówień, nie wysyła wiadomości, nie składa ofert kupna. Nie pobiera danych innych sprzedawców
i nie udostępnia pobranych danych na zewnątrz.

## 2. Rodzaj aplikacji i autoryzacja

| | |
|---|---|
| Poziom dostępu | aplikacja prywatna — na potrzeby własnej firmy |
| Rodzaj | aplikacja z dostępem do przeglądarki (`authorization_code`) |
| Użytkownicy | wyłącznie konta sprzedawcy naszej firmy; zgodę udziela właściciel konta |
| Przekierowanie | serwer automatyzacji firmy (n8n) oraz adres lokalny do testów |
| Tokeny | token dostępu odświeżany przed wygaśnięciem; każdy nowy refresh token zapisywany od razu, poprzedni nie jest używany ponownie |
| Identyfikacja | nagłówek `User-Agent` z nazwą aplikacji i wersją, zgodnie z wymaganiami Allegro |

## 3. Uprawnienia (wyłącznie odczyt)

| Scope | Zasoby | Do czego |
|---|---|---|
| `allegro:api:billing:read` | `GET /billing/billing-entries`, `GET /billing/billing-types` | opłaty i prowizje per zamówienie i oferta |
| `allegro:api:orders:read` | `GET /order/checkout-forms`, `GET /order/events`, `GET /order/customer-returns` | zamówienia, ich zmiany i zwroty |
| `allegro:api:sale:offers:read` | `GET /sale/offers` | stan własnych ofert, odwiedziny, obserwujący |
| `allegro:api:payments:read` | `GET /payments/payment-operations` | wpływy, wypłaty i zwroty wpłat |
| `allegro:api:profile:read` | `GET /me` | identyfikacja konta, z którego pochodzą dane |

Aplikacja nie korzysta z żadnych zakresów zapisu.

## 4. Przepływ danych

1. Harmonogram na serwerze firmy uruchamia pobieranie raz dziennie (poza godzinami szczytu).
2. Aplikacja pobiera przyrost danych od ostatniego przebiegu, z kilkudniowym zakładem na korekty
   opłat, stronicując wyniki zgodnie z limitami zasobów.
3. Dane trafiają do hurtowni danych firmy (Google BigQuery, region UE), gdzie są deduplikowane
   po identyfikatorach z Allegro.
4. Raporty korzystają wyłącznie z danych zagregowanych na potrzeby zarządcze firmy.

## 5. Ruch i limity

- Kilkaset do kilku tysięcy zapytań dziennie na konto — znacznie poniżej limitów Allegro.
- Zapytania wykonywane sekwencyjnie, bez równoległego zalewania API.
- Odpowiedź `429` powoduje wstrzymanie i ponowienie z rosnącym odstępem; błędy autoryzacji
  zatrzymują przebieg i wysyłają alarm do administratora.

## 6. Bezpieczeństwo i dane osobowe

- Client Secret i tokeny przechowywane wyłącznie w zaszyfrowanym magazynie poświadczeń serwera
  automatyzacji i w plikach z dostępem tylko dla administratora; nigdy w repozytorium kodu.
- Klucz nie jest udostępniany osobom trzecim.
- Dane kupujących ograniczone do minimum potrzebnego do łączenia zamówień (identyfikatory);
  w raportach nie są prezentowane dane osobowe.
- Dostęp do hurtowni mają wyłącznie upoważnieni pracownicy firmy.

## 7. Utrzymanie

Aplikację utrzymuje dział analityki firmy. Zmiany zakresu danych lub uprawnień wymagają decyzji
właściciela konta i ponownej zgody w Allegro.
