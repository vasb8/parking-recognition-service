# Диаграмма с переполнением

```mermaid
sequenceDiagram
    autonumber
    actor Camera as Камера парковки (ИБ, ИЗ1)
    participant Receive as Модуль приёма кадров
    participant Dispatch as Диспетчер
    participant Buffer as Буфер снимков
    participant Stats as Статистика моделирования
    participant Server as Сервер распознавания (ПЗ2)
    participant Board as Информационное табло

    Note over Server: Все приборы обрабатывают ранее назначенные кадры
    Note over Buffer: Буфер полон: [21, 22, 23], 21 — старейший
    Camera->>Receive: Сформировать и передать кадр 24 (ИБ, ИЗ1)
    Receive->>Dispatch: Передать кадр 24
    Dispatch->>Buffer: Проверить наличие свободного места
    Buffer-->>Dispatch: Свободных мест нет
    Dispatch->>Buffer: Вытеснить старейший кадр 21 (Д1ОО3)
    Buffer->>Stats: Зафиксировать отказ кадра 21
    Dispatch->>Buffer: Добавить кадр 24 в конец (Д1ОЗ2)
    Note over Buffer: Буфер: [22, 23, 24]
    loop Пока не наступит событие освобождения прибора
        Note over Dispatch,Server: Ожидание завершения ранее начатой обработки
    end
    Server->>Server: Завершить обработку ранее назначенного кадра
    Server->>Dispatch: Уведомить об освобождении прибора
    Dispatch->>Buffer: Извлечь последний ожидающий кадр (Д2Б2, LIFO)
    Buffer-->>Dispatch: Вернуть кадр 24
    Note over Dispatch,Server: Выбор прибора по приоритету номера (Д2П1)
    Dispatch->>Server: Передать кадр 24 на обслуживание
    Server->>Server: Обработать кадр 24 (ПЗ2)
    Server->>Board: Отправить результат распознавания кадра 24
```
