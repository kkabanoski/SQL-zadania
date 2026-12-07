SELECT nazwa,cena_netto from produkty WHERE aktywny = 1 AND cena_netto > 1000 ORDER by cena_netto desc
SELECT nazwa,cena_netto,marka from produkty WHERE cena_netto > 1000 ORDER by cena_netto desc LIMIT 10
SELECT imie, nazwisko, miasto, email, data_urodzenia FROM klienci WHERE miasto = 'Lublin' OR miasto = 'Kraków' AND data_urodzenia < 1990-01-01 ORDER BY nazwisko
SELECT nazwa, marka, cena_netto FROM produkty WHERE cena_netto BETWEEN 300 AND 1500 ORDER BY marka ASC, cena_netto DESC
SELECT * FROM produkty WHERE marka IN('SONY','JBL', 'Bose') AND cena_netto BETWEEN 300 AND 1500 ORDER BY marka ASC, cena_netto DESC
SELECT id_zamowienia, data_zamowienia, metoda_platnosci FROM zamowienia WHERE status = 'anulowane' AND data_zamowienia >= '2025-01-01' AND data_zamowienia < '2026-01-01' ORDER BY data_zamowienia DESC;
SELECT DISTINCT miasto FROM klienci ORDER BY miasto ASC;
SELECT kod_produktu, nazwa, data_dodania FROM produkty WHERE stan_magazynowy = 0 AND aktywny = 1
SELECT CONCAT(imie, ' ', UPPER(nazwisko)) AS klient FROM klienci ORDER BY id_klienta ASC LIMIT 20;
SELECT nazwa, LENGTH(nazwa) AS dlugosc FROM produkty WHERE LENGTH(nazwa) > 25 ORDER BY dlugosc DESC;
SELECT imie, nazwisko, LOWER(CONCAT(LEFT(imie, 1), nazwisko)) AS login FROM klienci ORDER BY id_klienta LIMIT 15;
SELECT SUBSTRING_INDEX(email, '@', -1) AS domena, COUNT(*) AS liczba_klientow FROM klienci WHERE email IS NOT NULL AND email LIKE '%@%'GROUP BY email ORDER BY liczba_klientow DESC;
SELECT id_produktu, nazwa, LOWER(REPLACE(nazwa, ' ', '-')) AS slug FROM produkty ORDER BY id_produktu ASC LIMIT 10;
SELECT id_zamowienia, data_zamowienia, uwagi FROM zamowienia WHERE LOWER(uwagi) LIKE 'faktur%' OR LOWER(uwagi) LIKE '% faktur%';
SELECT LPAD(CAST(id_klienta AS CHAR), 6, '0') AS numer_klienta, imie, nazwisko FROM klienci WHERE id_klienta BETWEEN 1 AND 12;
SELECT CONCAT(LEFT(imie, 1), '.', LEFT(nazwisko, 1), '.') AS inicjaly, UPPER(LEFT(miasto, 3)) AS skrot_miasta FROM klienci WHERE id_klienta BETWEEN 1 AND 10;
SELECT imie, nazwisko, CONCAT_WS(', ', kod_pocztowy, miasto) AS adres FROM klienci WHERE nazwisko LIKE '%ska' AND miasto = 'Warszawa';
SELECT nazwa, cena_netto, ROUND(cena_netto * 1.23, 2) AS cena_brutto, ROUND(cena_netto * 0.23, 2) AS kwota_vat FROM produkty ORDER BY cena_netto ASC LIMIT 15;
SELECT nazwa, cena_netto, CEIL(cena_netto) AS cena_w_gore, FLOOR(cena_netto) AS cena_w_dol FROM produkty ORDER BY cena_netto DESC LIMIT 15;
SELECT id_pozycji, ilosc, cena_jednostkowa, rabat_proc, ROUND(ilosc * cena_jednostkowa * (1 - rabat_proc / 100.0), 2) AS wartosc_po_rabacie FROM  pozycje_zamowien WHERE id_zamowienia = 100;
SELECT pz.id_pozycji, p.nazwa AS nazwa_produktu, pz.cena_jednostkowa, p.cena_netto, ABS(pz.cena_jednostkowa - p.cena_netto) AS roznica FROM pozycje_zamowien pz INNER JOIN produkty p ON pz.id_produktu =p.id_produktu ORDER BY roznica DESC LIMIT 10;
SELECT nazwa, cena_netto, ROUND((cena_netto * 1.23) / 12, 2) AS rata_brutto FROM produkty WHERE cena_netto > 1000 ORDER BY rata_brutto DESC;
SELECT nazwisko, pensja,pensja * 12 AS pensja_roczna, ROUND(pensja * 1.07, 0) AS pensja_po_podwyzce, MOD(pensja, 1000) AS reszta_z_dzielenia FROM pracownicy;
SELECT nazwa, cena_netto, ROUND(SQRT(cena_netto), 2) AS pierwiastek_ceny, POWER(cena_netto, 2) AS cena_do_kwadratu FROM produkty WHERE id_kategorii = 15;
SELECT id_zamowienia, id_produktu, ilosc, cena_jednostkowa, rabat_proc, ROUND(ilosc * cena_jednostkowa * rabat_proc / 100.0, 2) AS kwota_rabatu FROM pozycje_zamowien WHERE id_zamowienia BETWEEN 1 AND 200 AND rabat_proc > 0 ORDER BY kwota_rabatu DESC LIMIT 15;
SELECT YEAR(data_zamowienia), id_zamowienia FROM `zamowienia` ORDER BY year(data_zamowienia) DESC;
SELECT imie, nazwisko, data_urodzenia, TIMESTAMPDIFF(year, data_urodzenia, '2026-11-23') as wiek froM `klienci` WHERE  TIMESTAMPDIFF(year, data_urodzenia, '2026-11-23') > 65 ORDER by wiek desc;
SELECT metoda_platnosci, ROUND(AVG(DATEDIFF(data_wysylki, data_zamowienia)), 2) AS sredni_czas_wysylki FROM zamowienia WHERE data_wysylki IS NOT NULL GROUP BY metoda_platnosci;

SELECT id_zamowienia, DATE_FORMAT(data_zamowienia, '%d.%m.%Y %H:%i') AS sformatowana_data, status FROM zamowienia WHERE data_zamowienia >= '2026-11-01' AND data_zamowienia < '2026-12-01' ORDER BY data_zamowienia ASC;
SELECT ELT(WEEKDAY(data_zamowienia) + 1, 'Poniedziałek', 'Wtorek', 'Środa', 'Czwartek', 'Piątek', 'Sobota', 'Niedziela' ) AS dzien_tygodnia, COUNT(*) AS liczba_zamowien FROM zamowienia GROUP BY WEEKDAY(data_zamowienia) ORDER BY WEEKDAY(data_zamowienia);
SELECT COUNT(*) AS liczba_zamowien FROM zamowienia WHERE WEEKDAY(data_zamowienia) IN (5, 6) AND TIME(data_zamowienia) > '20:00:00';
SELECT id_zamowienia, data_dostarczenia, DATE_ADD(data_dostarczenia, INTERVAL 14 DAY) AS termin_zwrotu FROM zamowienia WHERE data_dostarczenia >= '2026-10-01' AND data_dostarczenia < '2026-11-01';
SELECT YEAR(data_zamowienia) AS rok, QUARTER(data_zamowienia) AS kwartal, COUNT(*) AS liczba_zamowien FROM zamowienia GROUP BY YEAR(data_zamowienia), QUARTER(data_zamowienia) ORDER BY rok ASC, kwartal ASC;
SELECT id_klienta, imie, nazwisko, data_rejestracji FROM klienci WHERE DAY(data_rejestracji) = DAY(LAST_DAY(data_rejestracji));
SELECT id_zamowienia, status, data_zamowienia, TIMESTAMPDIFF(HOUR, data_zamowienia, '2026-11-23 12:00:00') AS godziny_oczekiwania FROM zamowienia WHERE status IN ('nowe', 'oplacone') AND TIMESTAMPDIFF(HOUR, data_zamowienia, '2026-11-23 12:00:00') > 24 ORDER BY godziny_oczekiwania DESC;
SELECT id_pracownika, imie, nazwisko, TIMESTAMPDIFF(YEAR, data_zatrudnienia, '2026-11-23') AS lata, TIMESTAMPDIFF(MONTH, data_zatrudnienia, '2026-11-23') % 12 AS dodatkowe_miesiace FROM pracownicy ORDER BY TIMESTAMPDIFF(MONTH, data_zatrudnienia, '2026-11-23') DESC;
SELECT imie, nazwisko, DAY(data_urodzenia) AS dzien_urodzin, YEAR(data_urodzenia) AS rok_urodzenia FROM klienci WHERE MONTH(data_urodzenia) = 11 ORDER BY dzien_urodzin ASC;
SELECT MONTH(data_zamowienia) AS numer_miesiaca, COUNT(*) AS liczba_zamowien FROM zamowienia WHERE YEAR(data_zamowienia) = 2025 GROUP BY MONTH(data_zamowienia) ORDER BY numer_miesiaca ASC;
SELECT COUNT(*) AS liczba_produktow, MIN(cena_netto) AS najnizsza_cena, MAX(cena_netto) AS najwyzsza_cena, ROUND(AVG(cena_netto), 2) AS srednia_cena, SUM(stan_magazynowy) AS laczny_stan_magazynowy FROM produkty;
SELECT miasto, COUNT(*) AS liczba_klientow FROM klienci GROUP BY miasto HAVING COUNT(*) >= 20 ORDER BY liczba_klientow DESC;
SELECT z.status, COUNT(DISTINCT z.id_zamowienia) AS liczba_zamowien, ROUND( SUM(p.ilosc * p.cena_jednostkowa * (1 - p.rabat_proc / 100)), 2 ) AS laczna_wartosc FROM zamowienia z JOIN pozycje_zamowien p ON z.id_zamowienia = p.id_zamowienia GROUP BY z.status ORDER BY z.status;
SELECT COUNT(DISTINCT id_klienta) AS liczba_klientow FROM zamowienia WHERE YEAR(data_zamowienia) = 2025;
SELECT id_dostawcy, GROUP_CONCAT( DISTINCT marka ORDER BY marka ASC SEPARATOR ', ' ) AS marki, COUNT(*) AS liczba_produktow FROM produkty GROUP BY id_dostawcy ORDER BY id_dostawcy;
SELECT id_klienta, COUNT(*) AS liczba_zamowien FROM zamowienia GROUP BY id_klienta HAVING COUNT(*) >= 25 ORDER BY liczba_zamowien DESC;
SELECT MONTH(z.data_zamowienia) AS numer_miesiaca, ROUND( SUM(p.ilosc * p.cena_jednostkowa * (1 - p.rabat_proc / 100)), 2 ) AS wartosc_sprzedazy FROM zamowienia z JOIN pozycje_zamowien p ON z.id_zamowienia = p.id_zamowienia WHERE YEAR(z.data_zamowienia) = 2026 AND z.status <> 'anulowane' GROUP BY MONTH(z.data_zamowienia) ORDER BY numer_miesiaca ASC;
SELECT COUNT(*) AS wszystkie_zamowienia, COUNT(id_pracownika) AS zamowienia_z_pracownikiem, COUNT(*) - COUNT(id_pracownika) AS zamowienia_online FROM zamowienia;
SELECT YEAR(data_zamowienia) AS rok, status, COUNT(*) AS liczba FROM zamowienia GROUP BY YEAR(data_zamowienia), status WITH ROLLUP;
SELECT metoda_platnosci, COUNT(*) AS liczba_zamowien, ROUND(AVG(koszt_dostawy), 2) AS sredni_koszt_dostawy, MAX(koszt_dostawy) AS najwiekszy_koszt_dostawy FROM zamowienia GROUP BY metoda_platnosci ORDER BY liczba_zamowien DESC;
SELECT stanowisko, COUNT(*) AS liczba_pracownikow, ROUND(AVG(pensja), 2) AS srednia_pensja, MIN(pensja) AS minimalna_pensja, MAX(pensja) AS maksymalna_pensja FROM pracownicy GROUP BY stanowisko HAVING COUNT(*) > 1;
SELECT id_produktu, SUM(ilosc) AS sprzedane_sztuki FROM pozycje_zamowien GROUP BY id_produktu ORDER BY sprzedane_sztuki DESC LIMIT 10;
SELECT p.nazwa, k.id_kategorii, d.nazwa, p.cena_netto FROM Produkty p INNER JOIN Kategorie k ON p.id_kategorii = k.id_kategorii INNER JOIN Dostawcy d ON p.id_dostawcy = d.id_dostawcy ORDER BY k.nazwa ASC, p.cena_netto DESC;
SELECT k.id_klienta, k.imie, k.nazwisko, k.data_rejestracji FROM klienci k LEFT JOIN zamowienia z ON k.id_klienta = z.id_klienta WHERE z.id_zamowienia IS NULL;
SELECT p.id_produktu, p.kod_produktu, p.nazwa, p.data_dodania FROM produkty p LEFT JOIN pozycje_zamowien z ON p.id_produktu = z.id_produktu WHERE z.id_produktu IS NULL;
SELECT p.imie, p.nazwisko, COALESCE(CONCAT(s.imie, ' ', s.nazwisko), 'brak') AS przelozony FROM pracownicy p LEFT JOIN pracownicy s ON p.id_przelozonego = s.id_pracownika;
SELECT k.nazwa AS podkategoria, n.nazwa AS kategoria_nadrzedna FROM kategorie K INNER JOIN kategorie n ON k.id_kategorii_nadrzednej = n.id_kategorii ORDER BY n.nazwa ASC, k.nazwa ASC;
SELECT z.id_zamowienia, z.data_zamowienia, CONCAT(k.imie, ' ', k.nazwisko) AS klient, COALESCE(CONCAT(p.imie, ' ', p.nazwisko), 'sklep online') AS pracownik, ROUND(SUM(pz.ilosc * pz.cena_jednostkowa * (1 - pz.rabat_proc / 100.0)), 2) AS wartosc_zamowienia FROM zamowienia z INNER JOIN klienci k ON z.id_klienta = k.id_klienta LEFT JOIN pracownicy p ON z.id_pracownika = p.id_pracownika INNER JOIN pozycje_zamowien pz ON z.id_zamowienia = pz.id_zamowienia WHERE z.id_zamowienia BETWEEN 1 AND 20 GROUP BY z.id_zamowienia, z.data_zamowienia, k.imie, k.nazwisko, p.imie, p.nazwisko ORDER BY z.id_zamowienia ASC;
SELECT k.imie, k.nazwisko, k.miasto, ROUND(SUM(pz.ilosc * pz.cena_jednostkowa * (1 - pz.rabat_proc / 100.0)), 2) AS suma_wydatkow FROM klienci k INNER JOIN zamowienia z ON k.id_klienta = z.id_klienta INNER JOIN pozycje_zamowien pz ON z.id_zamowienia = pz.id_zamowienia WHERE z.status <> 'anulowane' GROUP BY k.id_klienta, k.imie, k.nazwisko, k.miasto ORDER BY suma_wydatkow DESC LIMIT 5;
SELECT nad.nazwa AS kategoria_nadrzedna, ROUND(SUM(pz.ilosc * pz.cena_jednostkowa * (1 - pz.rabat_proc / 100.0)), 2) AS wartosc_sprzedazy FROM pozycje_zamowien pz INNER JOIN zamowienia z ON pz.id_zamowienia = z.id_zamowienia INNER JOIN produkty p ON pz.id_produktu = p.id_produktu INNER JOIN kategorie pod ON p.id_kategorii = pod.id_kategorii INNER JOIN kategorie nad ON pod.id_kategorii_nadrzednej = nad.id_kategorii WHERE z.status <> 'anulowane' GROUP BY nad.id_kategorii, nad.nazwa ORDER BY wartosc_sprzedazy DESC;
SELECT p.imie, p.nazwisko, p.stanowisko FROM pracownicy p LEFT JOIN zamowienia z ON p.id_pracownika = z.id_pracownika WHERE z.id_zamowienia IS NULL;
SELECT p.imie, p.nazwisko, COUNT(z.id_zamowienia) AS liczba_zamowien FROM pracownicy p INNER JOIN zamowienia z ON p.id_pracownika = z.id_pracownika WHERE z.status <> 'anulowane' GROUP BY p.id_pracownika, p.imie, p.nazwisko ORDER BY liczba_zamowien DESC;
SELECT d.nazwa, d.kraj, COALESCE(SUM(pz.ilosc), 0) AS sprzedane_sztuki FROM dostawcy d LEFT JOIN produkty p ON d.id_dostawcy = p.id_dostawcy LEFT JOIN pozycje_zamowien pz ON p.id_produktu = pz.id_produktu GROUP BY d.id_dostawcy, d.nazwa, d.kraj ORDER BY sprzedane_sztuki DESC;
SELECT z.id_zamowienia, z.data_zamowienia, CONCAT(k.imie, ' ', k.nazwisko) AS klient, pz.ilosc, pz.cena_jednostkowa FROM zamowienia z INNER JOIN klienci k ON z.id_klienta = k.id_klienta INNER JOIN pozycje_zamowien pz ON z.id_zamowienia = pz.id_zamowienia INNER JOIN produkty p ON pz.id_produktu = p.id_produktu WHERE p.nazwa = 'Sony PlayStation 5' ORDER BY z.data_zamowienia DESC, z.id_zamowienia DESC LIMIT 10;
