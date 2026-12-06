# test-repository
just to tamper a little in this thing

Test-project 1
## Projekt 1: IP & URL Reputation Checker (Blue Team / SOC)
* **Cel:** Automatyzacja analizy podejrzanych adresów IP oraz linków (OSINT / Threat Intelligence).
* **Jak to działa:**
 1. Skrypt pobiera listę podejrzanych adresów IP z pliku tekstowego lub terminala.
 2. Łączy się przez REST API z bazami zagrożeń (**AbuseIPDB** oraz **VirusTotal**) przy użyciu klucza `API_Key`.
 3. Parsuje odpowiedź w formacie **JSON** i ocenia poziom ryzyka (*abuseConfidenceScore*).
 4. Generuje czytelny raport (lub listę adresów do zablokowania na firewallu).
* **Technologie:** Python (`requests`, `json`), AbuseIPDB API, VirusTotal API.
* **Środowisko testowe (Sandbox):** Darmowe konta API + testowe adresy IP z list zagrożeń (np. węzły wyjściowe Tor).
* **Status:** `[ ] Do napisania`

