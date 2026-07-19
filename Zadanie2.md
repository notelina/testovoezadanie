Zadanie2
1. Пример REST API запроса
GET /api/v1/partner-stores
Host: api.petrushka-green.ru
Authorization: Bearer <token>
Accept: application/json

2. Пример ответа (JSON)
{
  "stores": [
    {
      "id": 1,
      "name": "Магнит",
      "logoUrl": "https://cdn.petrushka-green.ru/partners/magnit.png",
      "description": "Сеть продуктовых магазинов",
      "externalUrl": "https://magnit.ru"
    },
    {
      "id": 2,
      "name": "Лента",
      "logoUrl": "https://cdn.petrushka-green.ru/partners/lenta.png",
      "description": "Гипермаркеты и супермаркеты",
      "externalUrl": "https://lenta.com"
    },
    {
      "id": 3,
      "name": "Перекрёсток",
      "logoUrl": "https://cdn.petrushka-green.ru/partners/perekrestok.png",
      "description": "Доставка продуктов",
      "externalUrl": "https://perekrestok.ru"
    }
  ]
}
