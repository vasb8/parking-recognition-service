# Диаграмма без переполнения

```mermaid
sequenceDiagram
    autonumber
    actor Camera as Камера парковки (ИБ, ИЗ1)
    participant Receive as Модуль приёма кадров
    participant Dispatch as Диспетчер
    participant Buffer as Буфер снимков
    participant Server as Сервер распознавания (ПЗ2)
    participant Board as Информационное табло

    Camera->>Receive: Сформировать и передать кадр (ИБ, ИЗ1)
    Receive->>Dispatch: Новая заявка на анализ
    alt Есть свободный прибор
        Note over Dispatch,Server: Выбрать свободный прибор с приоритетом по номеру (Д2П1)
        Dispatch->>Server: Передать кадр на обслуживание
        Server->>Server: Обработать кадр (ПЗ2)
        Server->>Board: Отправить результат распознавания
    else Все приборы заняты, буфер не полон
        Note over Server: Ранее назначенный кадр уже обрабатывается
        Dispatch->>Buffer: Добавить новый кадр в конец (Д1ОЗ2)
        loop Пока не наступит событие завершения обслуживания
            Note over Dispatch,Server: Ожидание ближайшего события календаря (прибора)
        end
        Server->>Server: Завершить ранее назначенную обработку
        Server->>Dispatch: Уведомить об освобождении прибора
        Dispatch->>Buffer: Извлечь последний ожидающий кадр (Д2Б2, LIFO)
        Buffer-->>Dispatch: Вернуть выбранный кадр
        Note over Dispatch,Server: Выбрать освободившийся прибор (Д2П1)
        Dispatch->>Server: Передать выбранный кадр на обслуживание
        Server->>Server: Обработать кадр (ПЗ2)
        Server->>Board: Отправить результат распознавания
    end
```
