# Задание 3. Архитектура PUSH-уведомлений

## Верхнеуровневая схема

```mermaid
flowchart LR

A[Мобильное приложение] --> B[API Gateway]

subgraph Backend
C[Order Service]
D[Cart Service]
E[Marketing Service]
F[Notification Service]
G[(Message Broker)]
H[(База уведомлений)]
end

C --> G
D --> G
E --> G

G --> F

F --> H

F --> I[Firebase Cloud Messaging / APNs]

I --> A
```

## Описание работы

1. Пользователь регистрирует устройство в мобильном приложении.
2. Приложение передает push-токен на backend.
3. Токен сохраняется в Notification Service.
4. Микросервисы публикуют события в брокер сообщений:
   - заказ отменен;
   - товар долго находится в корзине;
   - маркетинговая рассылка;
   - изменение статуса заказа.
5. Notification Service получает события из брокера.
6. Notification Service формирует текст уведомления.
7. Notification Service отправляет push через Firebase Cloud Messaging (Android) или APNs (iOS).
8. Уведомление приходит пользователю в мобильное приложение.
9. Информация об отправке сохраняется в базе уведомлений.

## Используемые компоненты

- API Gateway
- Order Service
- Cart Service
- Marketing Service
- Message Broker (Kafka/RabbitMQ)
- Notification Service
- Firebase Cloud Messaging (FCM)
- Apple Push Notification Service (APNs)
- База уведомлений

## Почему такое решение

- Слабая связанность микросервисов через брокер сообщений.
- Легко добавлять новые типы уведомлений.
- Notification Service отвечает только за отправку уведомлений.
- Решение хорошо масштабируется при росте нагрузки.
```
