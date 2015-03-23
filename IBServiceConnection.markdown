# Сервисное соединение (IBServiceConnection)

Сущность сервисного соединения представляет сервисное соединение с маяком, которое используется для изменения параметров маяка. 

## Методы и свойства сервисного соединения.

1. [Proximity UUID. (Свойство)](#1-proximity-uuid)
2. [Major. (Свойство)](#2-major)
3. [Minor. (Свойство)](#3-minor)
4. [Measured Power. (Свойство)](#4-measured-power)
5. [Power Level. (Свойство)](#5-power-level)
6. [Pairing Password. (Свойство)](#6-pairing-password)
7. [Broadcasting Interval. (Свойство)](#7-broadcasting-interval)
8. [Manufacturer Name. (Свойство)](#8-manufacturer-name)
9. [Firmware Revision. (Свойство)](#9-firmware-revision)
10. [Hardware Revision. (Свойство)](#10-hardware-revision)
11. [Battery Level. (Свойство)](#11-battery-level)
12. [Завершение соединения. (Метод)](#12)
13. [Запрос перезагрузки устройства. (Метод)](#13)
14. [Установка наблюдателя. (Свойство)](#14)

### 1. Proximity UUID. (Свойство)

#### Описание
Свойство Proximity UUID, соответствует характеристике FFF1.

#### Возвращаемое значение
[Параметр](IBServiceParameters) типа UUID с поддержкой чтения и записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceUUIDParameter> proximityUUID;
```

#### Интерфейс Android

```java
 IBServiceParameter<UUID> getProximityUUID();
```

### 2. Major. (Свойство)

#### Описание
Свойство Major, соответствует характеристике FFF2.

#### Возвращаемое значение
[Параметр](IBServiceParameters) числового типа с поддержкой чтения и записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceNumericParameter> major;
```

#### Интерфейс Android

```java
 IBServiceParameter<Integer> getMajor();
```

### 3. Minor. (Свойство)

#### Описание
Свойство Minor, соответствует характеристике FFF3.

#### Возвращаемое значение
[Параметр](IBServiceParameters) числового типа с поддержкой чтения и записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceNumericParameter> minor;
```

#### Интерфейс Android

```java
 IBServiceParameter<Integer> getMinor();
```

### 4. Accuracy Adjust. (Свойство)

#### Описание
Свойство Accuracy Adjust (Measured Power), соответствует характеристике FFF4. Должно быть установлено в значение rssi, измеренном на расстоянии 1м.

#### Возвращаемое значение
[Параметр](IBServiceParameters) числового типа с поддержкой чтения и записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceNumericParameter> accuracyAdjust;
```

#### Интерфейс Android

```java
 IBServiceParameter<Integer> getAccuracyAdjust();
```

### 5. Power Level. (Свойство)

#### Описание
Свойство Power Level, соответствует характеристике FFF5. Мощность излучения. Изменение мощности излучения изменяет также параметр Accuracy Adjust.

#### Возвращаемое значение
[Параметр](IBServiceParameters) числового типа с поддержкой чтения и записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceNumericParameter> powerLevel;
```

#### Интерфейс Android

```java
 IBServiceParameter<Integer> getPowerLevel();
```

### 6. Pairing Password. (Свойство)

#### Описание
Свойство Pairing Password, соответствует характеристике FFF6. Пароль, запрашиваемый при создании пары (доверенного соединения).

#### Возвращаемое значение
[Параметр](IBServiceParameters) строкового типа с поддержкой только записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceWriteOnlyStringParameter> pairingPassword;
```

#### Интерфейс Android

```java
  IBServiceWriteOnlyParameter<String> getPairingPassword();
```

### 7. Broadcasting Cycle. (Свойство)

#### Описание
Свойство Broadcasting Cycle, соответствует характеристике FFF7. Интервал рассылки.

#### Возвращаемое значение
[Параметр](IBServiceParameters) числового типа с поддержкой чтения и записи.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceNumericParameter> broadcastingCycle;
```

#### Интерфейс Android

```java
 IBServiceParameter<Integer> getBroadcastingCycle();
```

### 8. Manufacturer Name. (Свойство)

#### Описание
Свойство Manufacturer Name, соответствует характеристике 2A29. Название производителя (iBecom).

#### Возвращаемое значение
[Параметр](IBServiceParameters) строкового типа с поддержкой только чтения.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceReadOnlyStringParameter> manufacturerName;
```

#### Интерфейс Android

```java
 IBServiceReadOnlyParameter<String> getManufacturerName();
```

### 9. Firmware Revision. (Свойство)

#### Описание
Свойство Firmware Revision, соответствует характеристике 2A26. Индекс программного обеспечения.

Текущая версия ПО: NXXX
N – R–релиз, T–тест, B–бета.
XXX – номер релиза

#### Возвращаемое значение
[Параметр](IBServiceParameters) строкового типа с поддержкой только чтения.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceReadOnlyStringParameter> firmwareRevision;
```

#### Интерфейс Android

```java
 IBServiceReadOnlyParameter<String> getFirmwareRevision();
```

### 10. Hardware Revision. (Свойство)

#### Описание
Свойство Hardware Revision, соответствует характеристике 2A27. Индекс аппаратной части.

Текущая версия устройства: YZXNNN
Y – буква, показывающая основной сервис,
реализуемый устройством,
Z, X – буква или цифра - расширяющее описание, NNN - цифра, номер версии

#### Возвращаемое значение
[Параметр](IBServiceParameters) строкового типа с поддержкой только чтения.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceReadOnlyStringParameter> hardwareRevision;
```

#### Интерфейс Android

```java
 IBServiceReadOnlyParameter<String> getHardwareRevision();
```

### 11. Battery Level. (Свойство)

#### Описание
Свойство Battery Level, соответствует характеристике 2A19. Текущий уровень батареи в процентах.

#### Возвращаемое значение
[Параметр](IBServiceParameters) числового типа с поддержкой только чтения.

#### Интерфейс iOS

```objc
 @property (readonly, nonatomic) id<IBServiceReadOnlyNumericParameter> batteryLevel;
```

#### Интерфейс Android

```java
 IBServiceReadOnlyParameter<Integer> getBatteryLevel();
```

### 12. Завершение соединения. (Метод)

#### Описание
Завершение соединения. Все объекты, связанные с ним становятся невалидными.

#### Параметры
errorBlock - блок (замыкание) вызываемое, после завершения операции. Возвращает ошибку при ее возникновении. При успешном выполнении возвращает нулевой указатель.


#### Возвращаемое значение
Отсутствует.


#### Интерфейс iOS

```objc
 - (void) disconnect:(void(^)(NSError* error))errorBlock;
```

#### Интерфейс Android

```java
 void disconnect(IBBlock<IBError>errorBlock);
```

### Запрос перезагрузки устройства. (Метод)

#### Описание
Записывает в характеристику 0xFFFF значение "RESTART", что указывает маяку необходимость выполнить мягкую перезагрузку. 

#### Параметры
errorBlock - блок (замыкание) вызываемое, после завершения операции. Возвращает ошибку при ее возникновении. При успешном выполнении возвращает нулевой указатель. (только в версии для Android)

#### Возвращаемое значение
Отсутствует.

#### Интерфейс iOS

```objc
 - (void) requestReboot;
```

#### Интерфейс Android

```java
 void requestReboot(IBBlock<IBError> errorBlock);
```

### 14. Установка наблюдателя. (Свойство)

#### Описание
Установка [наблюдателя сервисного соединения](IBServiceConnectionDelegate), используется для отслеживания разрыва со-единения и возникновения ошибок.

#### Устанавливаемое значение
Экземпляр класса, реализующий интерфейс [IBServiceConnectionDelegate/IBServiceConnectionListener](IBServiceConnectionDelegate).

#### Интерфейс iOS

```objc
 @property (weak, nonatomic) id<IBServiceConnectionDelegate> delegate;
```

#### Интерфейс Android

```java
 void setListener(IBServiceConnectionListener listener);
```

---
[Назад](serviceAPI)




