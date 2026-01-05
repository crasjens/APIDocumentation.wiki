### ======================================================
### DEL 1: 15 UNIVERSELLE SPØRGSMÅL TIL UDVIKLEREN
### ======================================================

1. Hvilket konkret forretningsproblem løser dette API?
2. Hvem er målgruppen (interne vs. eksterne udviklere)?
3. Hvad er Base URL til hhv. Production og Sandbox/Staging?
4. Hvilken autentificeringstype benyttes (API Key, OAuth2, JWT)?
5. Præcis hvor i Headeren skal credentials placeres (f.eks. Authorization: Bearer)?
6. Hvilke "scopes" eller rettigheder kræver de forskellige kald?
7. Hvilke parametre er obligatoriske (Required) for dette endpoint?
8. Hvilke datatyper forventes (string, integer, boolean, ISO-dato)?
9. Findes der begrænsninger på input (maks karakterer, intervaller)?
10. Er der afhængigheder (skal man kalde endpoint A før man kan bruge B)?
11. Hvordan ser en komplet succesfuld JSON-respons (200 OK) ud?
12. Understøtter API'et filtrering, sortering eller paginering af data?
13. Hvilke specifikke fejlkoder returneres, og hvad betyder de i denne kontekst?
14. Hvad er Rate Limiting (hvor mange kald må man lave pr. tidsenhed)?
15. Hvordan håndteres versionering (f.eks. /v1/ i URL eller via Headers)?

### ======================================================
### DEL 2: ENDPOINT DOKUMENTATIONSSKABELON
### ======================================================

# [METODE] /sti/til/endpoint

> Kort beskrivelse af hvad endpointet gør.

## 🚦 Info
* **URL:** `/api/v1/resource`
* **Metode:** `GET` | `POST` | `PUT` | `DELETE`
* **Autentificering:** `Ja` (Bearer Token)

## 📥 Request

### Headers
| Header | Værdi | Påkrævet |
| :--- | :--- | :--- |
| `Content-Type` | `application/json` | Ja |
| `Authorization` | `Bearer <token>` | Ja |

### Query Parametre
| Parameter | Type | Beskrivelse |
| :--- | :--- | :--- |
| `limit` | `int` | Antal resultater |

### Request Body (JSON)
```json
{
  "eksempel_felt": "string",
  "antal": 0
}
```

## 📤 Response

### Success (200 OK)
```json
{
  "id": 1,
  "status": "success",
  "data": []
}
```

### Error Responses
| Status | Type | Beskrivelse |
| :--- | :--- | :--- |
| 400 | Bad Request | Ugyldig JSON formatering |
| 401 | Unauthorized | Ugyldig eller manglende token |

## 💻 cURL Eksempel
```bash
curl -X GET "[https://api.domæne.dk/v1/resource](https://api.domæne.dk/v1/resource)" \
  -H "Authorization: Bearer DIN_TOKEN" \
  -H "Content-Type: application/json"
```

### ======================================================
### DEL 3: SIDEBAR MENU SKABELON (_Sidebar.md)
### ======================================================

### 📘 Generel Info
* [[Introduktion|Home]]
* [[Autentificering|Auth]]
* [[Fejlkoder|Errors]]

### 🚀 API Endpoints
* **Brugere**
  * [[Hent alle brugere|GET-Users]]
  * [[Opret ny bruger|POST-User]]
* **Ordrer**
  * [[Hent ordrer|GET-Orders]]