# Smart Contract Deployment Issue (Repeated Creation & Rate Limit)

## Опис
Створення угоди працює коректно лише при першому виклику. Якщо угода вже була створена раніше, повторна спроба ініціалізації призводить до помилок під час деплою смарт-контракту.

Проблема проявляється як в автоматичному флоу прийняття запиту, так і при ручному виклику тестового ендпоінту.

---

## Поточний статус
🟡 Partially Broken

- Перше створення угоди — ✅ працює
- Повторне створення угоди — ❌ помилка деплою
- Кілька повторних спроб — ❌ `429 Too Many Requests`

---

## Деталі помилок

### 1. Помилка при повторному деплої
Виникає при повторній спробі створити угоду:

```json
{
  "error": {
    "code": "BAD_REQUEST",
    "message": "Failed to create contract: Failed to deploy smart contract: Failed to deploy smart contract: BitBuilder overflow"
  }
}
```
## 2. Rate limit після кількох помилок

Після кількох помилок `BitBuilder overflow` починає повертатись помилка `429`:

```json
{
  "error": {
    "code": "BAD_REQUEST",
    "message": "Failed to deploy smart contract: Failed to deploy smart contract: Request failed with status code 429"
  }
}
```
## 🟢 Виправлено: Помилка `reading 'length'`
Раніше процес створення угоди був повністю заблокований через некоректне звернення до властивості `.length` у об'єкті, який не було ініціалізовано (`undefined`).

**Статус:** ✅ Виправлено. Перше створення угоди тепер повертає валідну адресу смарт-контракту в мережі TON.

---

## 🔴 Нова проблема: `BitBuilder overflow` при повторному виклику

Наразі виявлено баг, який виникає при спробі повторно ініціалізувати або прийняти той самий запит, для якого вже було створено контракт.

### Опис помилки
При повторному виклику ендпоінтів створення контракту бекенд намагається виконати деплой ще раз, що призводить до переповнення буфера даних (`BitBuilder overflow`) або обмеження частоти запитів.

**Помилка:**
```json
{
  "error": {
    "code": "BAD_REQUEST",
    "message": "Failed to create contract: Failed to deploy smart contract: Failed to deploy smart contract: BitBuilder overflow"
  }
}
```

## Сценарії відтворення

### 1. Автоматичний флоу (Landlord Accept Request)

Метод:
```http
PATCH /requests/:id/accept
```
- Перший виклик → ✅ контракт створюється успішно
- Повторний виклик → ❌ повертається помилка `BitBuilder overflow`

---

### 2. Ручне створення (Test Endpoint)

Метод:
```http
POST /contract/init
```
Request body:
```json
{
  "propertyId": "880e8400-e29b-41d4-a716-446655440003",
  "durationMonths": 12,
  "monthlyRent": 500,
  "depositAmount": 250,
  "currency": "USDT",
  "prepaidMonths": 3,
  "startDate": "2024-12-01"
}
```
- Перший виклик → ✅ успішно повертає smart_contract_address
- Повторні виклики → ❌ BitBuilder overflow
- Серія запитів → ❌ 429 Too Many Requests (обмеження TON провайдера)

## Очікуваний результат
Після виправлення, відповідь сервера при створенні угоди через `POST /contract/init` повинна містити валідну адресу смарт-контракту:

**Expected Response:**
```json
{
  "data": {
    "id": "aa0e8400-e29b-41d4-a716-446655440005",
    "state": "created",
    "smart_contract_address": "EQD4FSqGYorochSvs4_1JgyRyl5hd0SEos4g23jmP4vPz8kK",
    "created_at": "2024-12-15T10:00:00.000Z"
  }
}
```
