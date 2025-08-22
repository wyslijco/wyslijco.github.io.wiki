**Przewodnik dla organizacji po zatwierdzeniu**

![wyślij.co logo](https://github.com/wyslijco/wyslijco.github.io/assets/200957/65435e0b-d446-4a5c-b174-27e37c16e783)

---

## 🎯 Dla kogo jest ten przewodnik?

Twoja organizacja została już zatwierdzona i ma swoją stronę na wyślij.co? Świetnie! 
Ten przewodnik pomoże Ci **dodawać, edytować i usuwać produkty** ze swojej listy potrzeb.

## 🚀 Szybki start - edycja produktów

### 1️⃣ **Znajdź swój plik organizacji**
- Przejdź do [github.com/wyslijco/wyslijco.github.io/tree/main/organizations](https://github.com/wyslijco/wyslijco.github.io/tree/main/organizations)
- Znajdź plik **"twoja-organizacja.yaml"** (nazwa będzie najpewniej zgodna z adresem strony)

### 2️⃣ **Rozpocznij edycję**
- Kliknij **ikonę ołówka (Edit this file)** w prawym górnym rogu
- Przewiń do sekcji `produkty:` (na dole pliku)

### 3️⃣ **Wprowadź zmiany**
- Dodaj nowe produkty, usuń niepotrzebne lub edytuj istniejące
- Zachowaj format YAML (patrz przykłady poniżej)

### 4️⃣ **Zapisz zmiany**
- Na górze kliknij przycisk "Commit changes..."
- Dodaj opis zmian (np. "Dodanie nowej karmy dla kotów")
- Wybierz opcję "Create a new branch for this commit and start a pull request"
- Pojawi się pole z nazwą gałęzii (branch) - możesz zostawić domyślną nazwę
- Kliknij **"Commit changes"**
- GitHub przekieruje Cię do strony tworzenia nowego Pull Request (PR)
- Kliknij **"Create pull request"** (nie musisz nic zmieniać w tytule i opisie)

### 5️⃣ **Oczekaj na zatwierdzenie**
- Twoje zmiany będą sprawdzone przez zespół wyślij.co
- W razie wątpliwości otrzymasz komentarz w PR lub skontaktujemy się z Tobą i/lub organizacją
- Po zatwierdzeniu będą widoczne na Twojej stronie (zazwyczaj 1-2 dni)

---

## 📝 Format YAML - jak edytować produkty

### Podstawowa struktura produktów:
```yaml
produkty:
  - nazwa: "Nazwa produktu"
    link: "https://link-do-produktu.pl"
    opis: "Opcjonalny opis produktu" # można pominąć
    
  - nazwa: "Drugi produkt"
    link: "https://link-do-drugiego-produktu.pl"
```

### ✅ **Dodawanie nowego produktu:**
```yaml
produkty:
  - nazwa: "Istniejący produkt"
    link: "https://allegro.pl/oferta/123456"
    
  # DODAJ NOWY PRODUKT TUTAJ:
  - nazwa: "Karma dla kotów Whiskas 10kg"
    link: "https://allegro.pl/oferta/whiskas-10kg-789012"
    opis: "Karma dla kotów w schronisku"
```

### ✏️ **Edytowanie istniejącego produktu:**
```yaml
produkty:
  # PRZED:
  - nazwa: "Stara karma"
    link: "https://stary-link.pl"
    
  # PO EDYCJI:
  - nazwa: "Karma Royal Canin Adult 15kg"
    link: "https://allegro.pl/oferta/royal-canin-nowy-link-456789"
    opis: "Najlepsza karma dla naszych psiaków"
```

### ❌ **Usuwanie produktu:**
```yaml
produkty:
  - nazwa: "Produkt do zachowania"
    link: "https://allegro.pl/oferta/123456"
    
  # Ten produkt USUŃ - po prostu skasuj te 3 linie:
  # - nazwa: "Niepotrzebny produkt"
  #   link: "https://allegro.pl/oferta/789012"
  #   opis: "Ten opis też usuń"
    
  - nazwa: "Kolejny produkt do zachowania"
    link: "https://allegro.pl/oferta/345678"
```

---

## 🔍 Szczegółowy przykład edycji

### **Oryginalny plik (przed zmianami):**
```yaml
---
nazwa: Schronisko dla psów "Przyjazne łapki"
adres: przyjaznym-lapkom
strona: https://przyjazne-lapki.pl
krs: "1234567890"

dostawa:
  ulica: ul. Schroniskowa 15
  kod: 00-001
  miasto: Warszawa
  telefon: 123 456 789
  email: kontakt@przyjazne-lapki.pl

produkty:
  - nazwa: "Karma dla psów 10kg"
    link: "https://allegro.pl/oferta/karma-psy-10kg-111111"
    
  - nazwa: "Miski plastikowe"
    link: "https://allegro.pl/oferta/miski-plastikowe-222222"
```

### **Po edycji (dodanie, zmiana, usunięcie):**
```yaml
---
nazwa: Schronisko dla psów "Przyjazne łapki"
adres: przyjaznym-lapkom
strona: https://przyjazne-lapki.pl
krs: "1234567890"

dostawa:
  ulica: ul. Schroniskowa 15
  kod: 00-001
  miasto: Warszawa
  telefon: 123 456 789
  email: kontakt@przyjazne-lapki.pl

produkty:
  # ZMIENIŁEM: lepsza karma z opisem
  - nazwa: "Royal Canin Adult karma dla psów 15kg"
    link: "https://allegro.pl/oferta/royal-canin-15kg-333333"
    opis: "Najlepsza karma dla dorosłych psów"
    
  # USUNĄŁEM: miski plastikowe (już nie potrzebujemy)
  
  # DODAŁEM: nowe produkty
  - nazwa: "Kocyki polarowe dla psów"
    link: "https://allegro.pl/oferta/kocyki-polary-444444"
    opis: "Ciepłe kocyki na zimę"
    
  - nazwa: "Zabawki dla psów - piłki"
    link: "https://allegro.pl/oferta/pilki-dla-psow-555555"
    
  - nazwa: "Środek do czyszczenia kojców 5L"
    link: "https://allegro.pl/oferta/srodek-czyszczacy-666666"
```

**Uwaga** Powyższe komentarze w przykładach są dla wyjaśnienia zmian tutaj. 
Nie musisz umieszczać takich w swoim pliku.

---

## ⚠️ Najczęstsze błędy i jak ich unikać

### ❌ **Błędne wcięcia:**
```yaml
# ŹLE - za mało spacji przed myślnikiem
produkty:
- nazwa: "Produkt"
  link: "..."

# DOBRZE - dokładnie 2 spacje przed myślnikiem
produkty:
  - nazwa: "Produkt"
    link: "..."
```

### ❌ **Brak cudzysłowów dla polskich znaków:**
```yaml
# ŹLE - polskie znaki bez cudzysłowu
  - nazwa: Żywność dla dzieci
    
# DOBRZE - polskie znaki w cudzysłowach
  - nazwa: "Żywność dla dzieci"
```

### ❌ **Nieprawidłowy format:**
```yaml
# ŹLE - błędna struktura
produkty:
  - "Karma": "https://link.pl"
  
# DOBRZE - prawidłowa struktura
produkty:
  - nazwa: "Karma"
    link: "https://link.pl"
```

### ❌ **Mieszanie poziomów wcięć:**
```yaml
# ŹLE - różne wcięcia
produkty:
  - nazwa: "Produkt 1"
    link: "..."
      - nazwa: "Produkt 2"  # Za głęboko
  link: "..."  # Za płytko

# DOBRZE - jednolite wcięcia
produkty:
  - nazwa: "Produkt 1"
    link: "..."
  - nazwa: "Produkt 2"
    link: "..."
```

---

## 🛠️ Instrukcja krok po kroku - interfejs GitHub

### **Krok 1: Przejście do pliku**
1. Otwórz [github.com/wyslijco/wyslijco.github.io](https://github.com/wyslijco/wyslijco.github.io)
2. Kliknij folder **"organizations"**
3. Znajdź swój plik (np. `przyjaznym-lapkom.yaml`)
4. Kliknij na nazwę pliku

### **Krok 2: Rozpoczęcie edycji**
1. W prawym górnym rogu kliknij **ikonę ołówka** ("Edit this file")
2. Przewiń w dół do sekcji `produkty:`
3. Wprowadź zmiany zgodnie z przykładami wyżej

### **Krok 3: Podgląd zmian**
1. Kliknij zakładkę **"Preview changes"** aby zobaczyć różnice
2. **Zielone linie** = dodane elementy
3. **Czerwone linie** = usunięte elementy

### **Krok 4: Zapisanie zmian**
1. Przewiń na górę strony i kliknij przycisk **"Commit changes..."** (zielony przycisk)
2. W okienku, które się pojawi, w polu "Commit message" wpisz opis zmian:
   - ✅ "Dodanie karmy dla kotów i zabawek"
   - ✅ "Usunięcie niepotrzebnych produktów"
   - ✅ "Aktualizacja linków do produktów"
   - ❌ "Update" (za ogólne)
3. Wybierz **"Create a new branch for this commit and start a pull request"**
4. Kliknij **"Commit changes"**

### **Krok 5: Utworzenie Pull Request**
1. GitHub przekieruje Cię na stronę **"Open a pull request"**
2. Tytuł zostanie automatycznie uzupełniony
3. Możesz dodać opis w większym polu tekstowym (opcjonalnie)
4. Kliknij **"Create pull request"**

### **Krok 6: Śledzenie statusu**
1. Po utworzeniu PR otrzymasz link do śledzenia statusu
2. Zespół wyślij.co przejrzy zmiany (zazwyczaj 1-2 dni robocze)
3. Otrzymasz powiadomienie email o zatwierdzeniu lub komentarzach
4. Po zatwierdzeniu zmiany będą widoczne na Twojej stronie

---

## 🚨 Co zrobić gdy coś pójdzie nie tak?

### **Problem: "This field is invalid" przy zapisywaniu**
**Rozwiązanie:**
- Sprawdź wcięcia (2 spacje przed każdym myślnikiem)
- Upewnij się, że wszystkie cudzysłowy są zamknięte
- Każdy `link:` i `nazwa:` musi mieć spację po dwukropku

### **Problem: Zmiany nie są widoczne na stronie**
**Możliwe przyczyny:**
- Pull Request jeszcze nie został zatwierdzony
- Błąd w formacie YAML - sprawdź komentarze w PR
- Strona potrzebuje czasu na przebudowanie (do 10 minut)

### **Problem: Nie mogę znaleźć swojego pliku**
**Rozwiązanie:**
- Nazwa pliku = nazwa strony + `.yaml`
- Np. dla strony `wyslij.co/schronisku` → plik `schronisku.yaml`
- Użyj funkcji wyszukiwania w folderze (Ctrl+F)

### **Problem: Przypadkowo usunąłem/ję ważne dane**
**Rozwiązanie:**
- W Pull Request kliknij **"Close pull request"**
- Rozpocznij edycję od nowa
- Lub poproś o pomoc w komentarzu PR

---

## 💡 Przydatne wskazówki

### **🎯 Dobre praktyki:**
- **Aktualizuj regularnie** - sprawdzaj dostępność produktów co 2-3 miesiące
- **Różnorodność cen** - dodaj produkty w różnych przedziałach (20zł, 50zł, 100zł+)
- **Jasne nazwy** - "Karma Royal Canin 15kg" zamiast "Jedzenie dla psów"
- **Aktualne linki** - sprawdzaj czy linki działają przed dodaniem
- **Opisuj cel** - dodaj opis dlaczego potrzebujesz produktu

### **📈 Optymalizacja listy produktów:**
- **5-15 produktów** to optymalna liczba (nie przytłaczaj darczyńców)
- **Grupuj podobne** - wszystkie karmy razem, środki czyszczące razem
- **Priorytetyzuj** - umieszczaj najważniejsze produkty na górze
- **Sezonowość** - dodawaj produkty sezonowe (kocyki zimą, wentylatory latem)

### **🔗 Wybór sklepów:**
- **Allegro** - najczęściej używane, szerokie opcje dostaw, w tym darmoa dostawa z pakietem SMART
- **Sklepy internetowe** - często lepsze ceny hurtowe
- **Unikaj** - OLX, platform aukcyjnych, sklepów bez opinii

---

## ❓ Często zadawane pytania

### **P: Jak często mogę aktualizować produkty?**
O: Bez ograniczeń! Możesz aktualizować listę kiedy chcesz. Każda zmiana wymaga zatwierdzenia przez zespół.

### **P: Czy mogę dodać produkt z mojego lokalnego sklepu?**
O: Tak, jeśli sklep ma stronę internetową i umożliwia zamawianie online z dostawą.

### **P: Co jeśli produkt stanie się niedostępny?**
O: Zastąp go podobnym lub usuń z listy. Darczyńcy mogą informować nas o niedziałających linkach.

### **P: Czy mogę prosić o konkretną ilość produktu?**
O: Nie zalecamy. System nie śledzi ilości - każdy darczyńca kupuje ile może i chce. A darczyńców może być wielu.

### **P: Jak długo trwa zatwierdzenie zmian?**
O: Zazwyczaj 1-2 dni robocze. W przypadku świąt lub urlopów może to potrwać dłużej.

### **P: Czy mogę dodać produkty z kilku różnych sklepów?**
O: Tak! Możesz mieć produkty z Allegro, Amazon i innych sklepów internetowych w jednej liście.

### **P: Co zrobić jeśli pomylę się przy edycji?**
O: Spokojnie! Przed zatwierdzeniem zespół sprawdzi zmiany. Możesz też cofnąć PR i zacząć od nowa.

---

## 📞 Pomoc techniczna

### **🆘 Potrzebujesz pomocy?**
- **[GitHub Discussions](https://github.com/wyslijco/wyslijco.github.io/discussions)** - zadaj pytanie publicznie
- **[GitHub Issues](https://github.com/wyslijco/wyslijco.github.io/issues)** - zgłoś problem techniczny
- **Komentarz w PR** - napisz pytanie bezpośrednio w swoim Pull Request

### **📧 Kontakt alternatywny:**
Jeśli nie możesz skorzystać z GitHub, możesz odezwać się do nas na Instagramie [wyslij.co](https://instagram.com/wyslij_co).

---

## 📊 Przykłady skutecznych list produktów

### **Schronisko dla zwierząt:**
```yaml
produkty:
  - nazwa: "Royal Canin Adult karma dla psów 15kg"
    link: "https://allegro.pl/oferta/royal-canin-adult-15kg"
    opis: "Podstawowa karma dla dorosłych psów"
    
  - nazwa: "Kocyki polarowe dla psów 140x100cm"
    link: "https://allegro.pl/oferta/kocyki-polary-psy"
    opis: "Ciepłe kocyki na zimę"
    
  - nazwa: "Zabawki sznurkowe dla psów"
    link: "https://allegro.pl/oferta/zabawki-sznurkowe"
    
  - nazwa: "Środek dezynfekujący do kojców 5L"
    link: "https://allegro.pl/oferta/dezynfekcja-kojce-5l"
    opis: "Bezpieczny dla zwierząt"
    
  - nazwa: "Miski stalowe dla psów 1.5L"
    link: "https://allegro.pl/oferta/miski-stalowe-1-5l"
```

### **Dom dziecka:**
```yaml
produkty:
  - nazwa: "Pieluchy Pampers rozmiar 4 (164szt)"
    link: "https://allegro.pl/oferta/pampers-rozmiar-4"
    opis: "Dla dzieci 9-14kg"
    
  - nazwa: "Mleko modyfikowane Aptamil 2"
    link: "https://allegro.pl/oferta/aptamil-2-800g"
    opis: "Dla niemowląt 6-12 miesięcy"
    
  - nazwa: "Kredki świecowe 24 kolory"
    link: "https://allegro.pl/oferta/kredki-swiecowe-24"
    opis: "Do zajęć plastycznych"
    
  - nazwa: "Proszek do prania dla dzieci 3kg"
    link: "https://allegro.pl/oferta/proszek-dzieci-3kg"
    opis: "Hipoalergiczny"
```

---

**💝 Dziękujemy za aktualizowanie Twojej listy produktów!**  
*Im bardziej aktualna lista, tym łatwiej darczyńcom wybrać właściwe wsparcie.*
