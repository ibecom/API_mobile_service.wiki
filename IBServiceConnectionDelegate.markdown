# Наблюдатель соединения (IBServiceConnectionDelegate/IBServiceConnectionListener)

Сущность наблюдателя поведенческого шаблона проектирования издатель-подписчик для получения событий, связанных с соединением.

## Методы наблюдателя поиска

1. [Возникновение ошибки.](#1)
2. [Отсоединение.](#2)

### 1. Возникновение ошибки

#### Описание
Уведомляет клиентское ПО о возникновении ошибки соединения или связанных с ним объектов.


#### Параметры
* connection - объект соединения, вызвавший ошибку.
* error - объект ошибки.

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) connection:(id<IBServiceConnection>)connection didFailWithError:(NSError*)error;
```

#### Интерфейс Android

```java
 void onError(IBServiceConnection connection, IBError error);
```

### 2. Отсоединение.

#### Описание
Уведомляет о разрыве соединения с устройством или ошибке при выполнении этой операции.

#### Параметры
* connection - объект соединения, вызвавший событие.
* error - объект ошибки (равен нулевому указателю в случае успешного отсоединения).

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) connection:(id<IBServiceConnection>)connection disconnectedWithError:(NSError*)error;
```

#### Интерфейс Android

```java
 void onDisconnect(IBServiceConnection connection, IBError error);
```

---
[Назад](serviceAPI)