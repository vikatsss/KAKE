# Dokumentacja API (Dla Programisty Strony)

Twoja gra posiada własną bazę danych (SQLite) i API. Aby strona "Candy Cafe" mogła sprawdzać kody, musi połączyć się z Twoim serwerem.

## 1. Baza Danych
*   **Typ**: SQLite
*   **Plik lokalny**: `server/coupons.db`
*   **Struktura**: Tabela `coupons` (`code` TEXT, `status` TEXT, `created_at` DATETIME)

## 2. API: Sprawdzanie Kodów (Dla Candy Cafe)
Strona "Candy Cafe" powinna wysłać zapytanie do Twojego serwera, aby sprawdzić i zużyć kupon.

*   **Endpoint URL**: `http://[TWOJE_IP]:3000/api/redeem`
    *   *(Jeśli używasz tunelu: `https://twoj-link.loca.lt/api/redeem`)*
*   **Metoda**: `POST`
*   **Nagłówki (Headers)**:
    *   `Content-Type: application/json`
    *   `X-Admin-Password: CANDY_BOSS`  <-- **Klucz Uprawnień**
*   **Treść (Body)**:
    ```json
    {
      "code": "CANDY-XB123"
    }
    ```

### Odpowiedzi API:
*   **Sukces (Kupon ważny)**:
    ```json
    { "success": true, "message": "Kod poprawny! Rabat przyznany." }
    ```
*   **Błąd (Kupon zużyty)**:
    ```json
    { "success": false, "message": "Kod został już wykorzystany!" }
    ```
*   **Błąd (Nieprawidłowe hasło)**: Status `403 Forbidden`

## 3. Integracja w Oknie (Iframe)
Gra wysyła komunikaty do strony-matki:
*   `window.parent.postMessage({ type: 'GAME_SCORE', score: 20 }, '*')`
*   `window.parent.postMessage({ type: 'GAME_CLOSE' }, '*')`
