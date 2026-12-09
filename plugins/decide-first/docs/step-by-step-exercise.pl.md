[English](step-by-step-exercise.md) | [Polski](step-by-step-exercise.pl.md)

# Ćwiczenie krok po kroku: automatyzacja wniosków urlopowych

To 15-minutowe ćwiczenie odtwarza demo na żywo z webinaru *„AI napisało wymagania. Kto podjął decyzje?”*. Możesz je wykonać z zainstalowanym pluginem `decide-first` (VS Code Copilot, ChatGPT Project albo Microsoft Copilot) albo używając samych promptów w dowolnym czacie AI.

> **Bezpieczeństwo danych:** zacznij od tego fikcyjnego przykładu. Gdy zastosujesz metodę w swojej firmie, nie wklejaj danych osobowych, nazw klientów ani stawek do darmowego czatu.

---

## Część 1: Naiwny prompt („Przed”)

Otwórz **nowy czat** bez podpiętych skilli i wklej:

```text
Mamy 25 osób w firmie i ręcznie zatwierdzamy urlopy na mailu. Napisz prostą automatyzację, która będzie sama zatwierdzać wnioski urlopowe i pilnować, żeby nie było bałaganu.
```

### Na co zwrócić uwagę
- AI w kilka sekund wygeneruje długą, przekonującą specyfikację.
- Sprawdź, jakie **ciche decyzje** podjęło za Ciebie: narzędzia, których nie używasz (np. Slack), sprzeczne zasady akceptacji albo niejednoznaczne słowa typu *„5 dni”* (kalendarzowych czy roboczych?) i *„pracownik”* (UoP czy współpracownik B2B?).

---

## Część 2: Doprecyzuj przed startem (`requirements-clarifier`)

Otwórz **nowy czat** z zainstalowanym `decide-first` (albo w Projekcie ChatGPT / Copilocie z wgranymi plikami skilla).

### Krok 1: Zatrzymaj AI i rozdziel fakty od pytań

**Ze skillem:**
```text
Użyj requirements-clarifier na tym zleceniu:
"Mamy 25 osób w firmie i ręcznie zatwierdzamy urlopy na mailu. Napisz prostą automatyzację, która będzie sama zatwierdzać wnioski urlopowe i pilnować, żeby nie było bałaganu."
```

**Bez skilla (dowolny czat):**
```text
Pomóż mi doprecyzować zlecenie przed startem prac.
Nie pisz jeszcze wymagań ani projektu rozwiązania.

Zlecenie:
"Mamy 25 osób w firmie i ręcznie zatwierdzamy urlopy na mailu. Napisz prostą automatyzację, która będzie sama zatwierdzać wnioski urlopowe i pilnować, żeby nie było bałaganu."

Podziel odpowiedź na trzy krótkie sekcje:
1. Fakty: tylko to, co wynika wprost ze zlecenia.
2. Założenia, których nie wolno Ci przyjąć bez mojej zgody.
3. Maksymalnie 5 pytań, na które muszę odpowiedzieć jako właściciel procesu, zanim powstanie opis wymagań.

Odpowiedz w maksymalnie 15 linijkach, prostym językiem biznesowym, bez żargonu IT.
```

### Krok 2: Podejmij decyzje jako właściciel procesu

Odpowiedz w 5 krótkich punktach, dopisując na końcu, co jest **poza zakresem tej wersji**. Przykładowe odpowiedzi:

```text
Moje decyzje:
1. Automatyczna akceptacja dotyczy wyłącznie wniosków do 3 dni roboczych, gdy w dziale zostają co najmniej 2 osoby; reszta trafia do przełożonego.
2. Obejmuje planowany urlop wypoczynkowy (UoP); zwolnienia lekarskie i nieobecności ustawowe nigdy nie są blokowane przez system.
3. Współpracownicy B2B wpisują planowaną nieobecność w tym samym kalendarzu, bez akceptacji.
4. Powiadomienia idą wyłącznie mailem (nie używamy Slacka).
5. Poza zakresem tej wersji: aplikacja mobilna, integracja z kadrami/płacami i raporty zbiorcze.
```

### Krok 3: Wygeneruj półstronicowe zlecenie i 5 scenariuszy odbioru

- **Ze skillem `requirements-clarifier`:** po Kroku 2 skill sam wygeneruje zlecenie i 5 scenariuszy `Sytuacja -> Oczekiwany wynik`.
- **Bez skilla:** wklej ten prompt:

```text
Na podstawie wyłącznie podanych faktów i moich decyzji napisz krótki opis zlecenia dla wykonawcy:
1. Cel w jednym zdaniu.
2. Reguły biznesowe (krótka lista).
3. Co jest poza zakresem tej wersji.
4. Otwarte pytania, które nadal wymagają decyzji.
5. 5 scenariuszy sprawdzenia odbioru w formacie: Sytuacja -> Oczekiwany wynik (w tym co najmniej 2 przypadki brzegowe).

Sekcje 1 do 4 zmieść w maksymalnie pół strony. Nie dopisuj żadnych nowych funkcji ani narzędzi. Jeśli czegoś brakuje, wpisz to do otwartych pytań.
```

---

## Część 3: Audyt złośliwego wykonawcy (`hostile-contractor-review`)

Przetestuj wygenerowane zlecenie (albo dowolny swój gotowy dokument).

**Ze skillem:**
```text
Użyj hostile-contractor-review na powyższym zleceniu.
```

**Bez skilla (dowolny czat):**
```text
Przeczytaj ten dokument jak złośliwy wykonawca, który wykona go dosłownie i wykorzysta każdą lukę.
Wskaż:
1. Sprzeczności między punktami lub sekcjami (z cytatem obu fragmentów).
2. Pojedyncze słowa-pułapki (np. "dni", "urlop", "pracownik", "automatycznie", "niezwłocznie"), które można zinterpretować na dwa sposoby, z konkretnym przykładem rozjazdu.
3. Ciche założenia (narzędzia, role, progi lub wyjątki niewypisane wprost).
4. 3 rzeczy, które mogą pójść nie tak w pierwszym miesiącu działania.

Nie przepisuj dokumentu. Wskaż wyłącznie luki i decyzje należące do właściciela.
```

### Co sprawdzić
- Czy audyt wyłapał przypadki brzegowe, o których nie pomyślałeś (np. święta, anulowanie zatwierdzonego wniosku albo dwie osoby wysyłające wniosek w tej samej minucie)?
- Zdecyduj, które luki naprawdę mają znaczenie w pierwszej wersji, uzupełnij zlecenie, a resztę wpisz w **Poza zakresem**.

---

## Co zrobić w poniedziałek w pracy

Weź jedno prawdziwe zlecenie, ticket lub brief dla wykonawcy. Zastąp wrażliwe nazwy i stawki opisem ogólnym, przejdź przez **Część 2** i **Część 3**, a potem porównaj wynik ze swoim pierwotnym szkicem.
