# API-проекта

Базовый URL: `/api/v1`

## Аутентификация
- Регистрация: `POST /auth/register`
- Вход: `POST /auth/login` → `access_token`, `refresh_token`
- Обновление токена: `POST /auth/refresh`

### Пример
```http
POST /api/v1/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secret"
}
```
```http
200 OK
{
  "access_token": "jwt...",
  "refresh_token": "jwt..."
}
```

## Рестораны и меню
- Список ресторанов: `GET /restaurants?near=lat,lon&open_now=true`
- Меню ресторана: `GET /restaurants/{id}/menu`
- Поиск блюд: `GET /dishes?query=пицца&diet=gluten_free`

## Корзина и заказы
- Текущая корзина: `GET /cart`
- Добавить позицию: `POST /cart/items` `{ dish_id, qty }`
- Оформить заказ: `POST /orders` `{ address_id | pickup_point_id, slot, payment_method }`
- Заказ по id: `GET /orders/{id}`
- Трекинг: `GET /orders/{id}/tracking`

### Пример оформления
```http
POST /api/v1/orders
Authorization: Bearer <token>
Content-Type: application/json

{
  "restaurant_id": "uuid",
  "items": [{"dish_id":"uuid","qty":2}],
  "delivery": {"type":"delivery","address_id":"uuid"},
  "payment": {"method":"card"}
}
```

## Оплата
- Создать платеж: `POST /orders/{id}/pay`
- Вебхуки провайдера: `POST /payments/webhook`

## Отзывы
- Список: `GET /restaurants/{id}/reviews`
- Создать: `POST /restaurants/{id}/reviews` `{ rating, comment }`

## Акции/промокоды
- Проверить: `POST /promocodes/verify` `{ code, cart_total }`

## Админ
- CRUD ресторанов/меню/блюд: `/admin/*` (RBAC)
- Модерация отзывов, отчёты.

## Стандарты
- Ответы в JSON, ошибки — RFC 7807 (application/problem+json).
- Валидация через OpenAPI/Swagger (`/api/docs`).
