
### DEL 1: 15 UNIVERSELLE SPØRGSMÅL TIL UDVIKLEREN
---
### API-gennemgang

### Fase 1: Formål og Strategi
- [ ] **1. Forretningsværdi:** Hvilket konkret forretningsproblem løser dette API?
- [ ] **2. Målgruppe:** Hvem er den primære målgruppe (interne vs. eksterne udviklere)?

---

### Fase 2: Adgang og Sikkerhed
- [ ] **3. Miljøer:** Hvad er Base URL til hhv. Production og Sandbox/Staging?
- [ ] **4. Autentificering:** Hvilken autentificeringstype benyttes (API Key, OAuth2, JWT)?
- [ ] **5. Header:** Præcis hvor i Headeren skal credentials placeres (f.eks. `Authorization: Bearer`)?
- [ ] **6. Scopes:** Hvilke "scopes" eller rettigheder kræver de forskellige kald?

---

### Fase 3: Endpoint Arkitektur og Logik
- [ ] **7. Parametre:** Hvilke parametre er obligatoriske (Required) for dette endpoint?
- [ ] **8. Datatyper:** Hvilke datatyper forventes (string, integer, boolean, ISO-dato)?
- [ ] **9. Begrænsninger:** Findes der begrænsninger på input (maks karakterer, intervaller)?
- [ ] **10. Afhængigheder:** Skal man kalde endpoint A før man kan bruge B?

---

### Fase 4: Respons og Performance
- [ ] **11. Respons eksempel:** Hvordan ser en komplet succesfuld JSON-respons (200 OK) ud?
- [ ] **12. Data-styring:** Understøtter API'et filtrering, sortering eller paginering?
- [ ] **13. Fejlkoder:** Hvilke specifikke fejlkoder returneres, og hvad betyder de?
- [ ] **14. Rate Limiting:** Hvor mange kald må man lave pr. tidsenhed?


15. Hvordan håndteres versionering (f.eks. /v1/ i URL eller via Headers)?


### DEL 2: ENDPOINT DOKUMENTATIONSSKABELON
---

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

### DEL 3: SIDEBAR MENU SKABELON (_Sidebar.md)
---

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