# MyFinance

> Osobista aplikacja na Androida do ogarniania domowych finansów, budżetów, giełdy i kredytów.

Wszystko działa **lokalnie na telefonie**, bez konta i wysyłania danych na zewnętrzne serwery. Stan aplikacji zapisuje się automatycznie, a kopię zapasową możesz w każdej chwili zrzucić do pliku JSON.

---

## Główne funkcje

| Moduł | Co robi w aplikacji |
| :--- | :--- |
| **Konta i ruchy** | Wiele kont z podglądem łącznego salda, wydatki, wpływy i przelewy własne, wyszukiwarka, filtry oraz **import historii CSV z mBanku** |
| **Pulpit** | Łączny majątek, wykres pierścieniowy (*Donut*: majątek vs. wydatki), porównanie bieżącego i poprzedniego miesiąca, historia roczna oraz **budżety kategorii** |
| **Giełda** | Śledzenie spółek i obserwowanych tickerów, kursy, średnia cena zakupu, **zysk/strata w zł i %** oraz odświeżanie notowań |
| **Kredyty** | Kwota początkowa, pozostały dług, rata, termin płatności, **pasek postępu spłaty**, szybkie księgowanie wpłat oraz powiadomienia |
| **Kopia i tło** | Automatyczny zapis do `myfinance_state.json`, eksport i import backupu JSON oraz codzienne sprawdzanie terminów rat przez **WorkManager** |
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/8cf7b86a-9b0d-4dce-a0f3-5ab7e0e787ff" />

---

## Stos technologiczny

* **UI i język:** Kotlin, Jetpack Compose, Material 3
* **Dane i pliki:** lokalny JSON (`org.json`), eksport/import przez `MediaStore`
* **Tło i powiadomienia:** `WorkManager` (`CoroutineWorker`), powiadomienia Androida

---
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/ac3c6f8e-afd9-4817-ab81-2740959104f1" />
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/8aa0e4c3-1960-4476-a029-940c1acb73ae" />
<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/b6897a29-8eb2-44d0-af51-ccd2f3813498" />
