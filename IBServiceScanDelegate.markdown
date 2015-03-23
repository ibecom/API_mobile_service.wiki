# Наблюдатель поиска (IBServiceScanDelegate/IBServiceScanListener)

Сущность наблюдателя поведенческого шаблона проектирования издатель-подписчик для получения результатов об обнаруженных маяках в асинхронном режиме.

Клиентская часть реализует интерфейс наблюдателя и предоставляет реализацию менеджеру маяков. Менеджер маяков при обновлении данных вызывает методы сервисного наблюдателя для отображения данных в клиентской части.

## Методы наблюдателя поиска

1. [Нахождение маяка](#1)
2. [Потеря маяка](#2)
3. [Ошибка Bluetooth](#3)

### 1. Нахождение маяка

#### Описание
Вызывается при получении данных сканирования маяка или при их обновлении.

#### Параметры
* manager - ссылка на [сервисный менеджер маяков](IBServiceManager), приславший событие (только iOS).
* beacon - экземпляр объекта [маяк](IBServiceBeacon).

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) serviceManager:(id<IBServiceManager>)manager didScanBeacon:(id<IBServiceBeacon>)beacon;
```

#### Интерфейс Android

```java
 void onScanBeacon(IBServiceBeacon beacon);
```

### 2. Потеря маяка

#### Описание
Вызывается при потере маяка из зоны видимости.


#### Параметры
* manager - ссылка на [сервисный менеджер маяков](IBServiceManager), приславший событие (только iOS).
* beacon - экземпляр объекта [маяк](IBServiceBeacon).


#### Возвращаемое значение
Отсутствует.


#### Интерфейс iOS

```objc
 - (void) serviceManager:(id<IBServiceManager>)manager didLooseBeacon:(id<IBServiceBeacon>)beacon;
```

#### Интерфейс Android

```java
 void onLooseBeacon(IBServiceBeacon beacon);
```

### 3. Ошибка Bluetooth

#### Описание
Вызывается при возникновении проблемы bluetooth.

#### Параметры
problem - тип возникшей проблемы:

* IBBluetoothProblemUnsupported - Bluetooth не поддерживается на клиентском устройстве
* IBBluetoothProblemUnauthorized - доступ к Bluetooth запрещен на клиентском устройстве

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) bluetoothProblem:(IBBluetoothProblem)problem;
```

#### Интерфейс Android

```java
 void onBluetoothProblem(BluetoothProblem problem);
```


---
[Назад](serviceAPI)