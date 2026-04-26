# Kawiarnia

Prosty projekt w Javie realizujący prosty model obsługi zamówień w kawiarni.

## Opis
Program pozwala na tworzenie bazy produktów dostępnych w menu, rejestrowanie klientów oraz składanie zamówień. System automatycznie podlicza wartość koszyka i zarządza numeracją zamówień.

## Klasy

- **ProduktMenu** – przechowuje informacje o produkcie.
- **KlientKawiarni** – przechowuje dane klienta.
- **Zamowienie** – zarządza listą produktów w ramach jednego zakupu.
- **Main** – zawiera scenariusz testowy.

## Metody 

- **dodajProdukt** – dodawanie nowej pozycji do zamówienia
- **policzWartosc** – obliczanie sumy cen wszystkich produktów w zamówieniu
- **getLiczbaProduktow** – zwracanie łącznej liczby produktów stworzonych w systemie
- **getPelneDane** – wyświetlanie kompletu informacji o kliencie
- **oznaczJakoOplacone** – zmiana statusu płatności zamówienia
- **equals** – porównywanie czy dwa produkty są takie same na podstawie ich kodu

## Autor
Filip Cukierski s3035w