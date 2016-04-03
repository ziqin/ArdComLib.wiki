# 目录

- [`Messenger`](#messenger)
- [`Watcher`](#watcher)
- [`DigitalWatcher`](#digitalwatcher)
- [`AnalogWatcher`](#analogwatcher)
- [`AverageWatcher`](#averagewatcher)
- [`MultiWatcher`](#multiwatcher)
- [`TransWatcher`](#template-typename-t-transwatcher)

---

# Classes

## `Messenger`

### 介绍

建立串口通信，监听、接收并解析来自串口另一端的请求消息，根据请求读取被添加的 Watcher 的数据，并生成响应消息返回给串口的另一端。

### 继承关系

* 无父类
* 不可派生

### API

- `Messenger::Messenger(unsigned baudRate)`

 初始化 （参数：波特率）

- `Messenger::Messenger(unsigned baudRate, unsigned long timeout)`

 初始化 （参数：波特率，超时时长(ms)）

- `void Messenger::addWatcher(Watcher *watcher)`

 添加观察者 （参数：`Watcher`子类对象的地址）

- `void Messenger::work()`

 开始工作：监听、接收、解析、响应

### 示例

```c++
Messenger msgr(9600);
msgr.addWatcher(&watcher);
msgr.work();
```

---

## `Watcher`

### 介绍

观察者基类，定义观察者的接口。

### 继承关系

* 无父类
* 不可创建实例

### API

- `Watcher(const String& name)`

 初始化（参数：名称）

- `const String& name() const`

 返回该`Watcher`实例的名称

- `virtual Variant value()`

 返回该`Watcher`实例的读数

---

## `DigitalWatcher`

### 介绍

数字信号观察者，用于读取普通的数字信号传感器。

### 继承关系

* 继承自`Watcher`

### API

- `DigitalWatcher(const String& name, uint8_t pin)`

 初始化 （参数：名称，引脚编号）

- `virtual Variant value() override`

 返回该实例对应的数字信号传感器的读数，`HIGH`则返回`true`，`LOW`返回`false`

### 示例

```c++
DigitalWatcher human("Human", 7);
```

---

## `AnalogWatcher`

### 介绍

模拟信号观察者，用于读取普通的模拟信号传感器。

### 继承关系

- 继承自`Watcher`

### API

- `AnalogWatcher(const String& name, uint8_t pin)`

 初始化 （参数：名称，引脚编号）
 
- `virtual Variant value() override`

 返回该实例对应的模拟信号传感器的读数，其值为 0-1023 之间的整数。
 
### 示例

```c++
AnalogWatcher light("Sunlight", 0);
```

---

## `AverageWatcher`

### 介绍

连续多次读取模拟传感信号传感器，并取平均值。

### 继承关系

- 继承自`AnalogWatcher`
- 不可派生

### API

- `AverageWatcher(const String& name, uint8_t pin, unsigned times)`

 初始化 （参数：名称，引脚编号，连续读取次数）

- `Variant value() override`

 返回该实例对应的模拟信号传感器的多次读数的平均值，其值为 0-1023 之间的浮点数。

### 示例

```c++
AverageWatcher light("Sunlight", 0, 5);
```

---

## `MultiWatcher`

### 介绍

读取多个模拟信号传感器，并取平均值。

### 继承关系

- 继承自`Watcher`
- 不可派生

### API

- `MultiWatcher(const String& name)`

 初始化 （参数：名称）
 
- `void addSensor(uint8_t pin)`

 添加模拟信号传感器 （参数：引脚编号）
 
- `Variant value() override`

 返回该实例对应的多个传感器读数的平均值，其值为 0-1023 之间的浮点数

### 示例

```c++
MultiWatcher light("Sunlight");
light.addSensor(0);
light.addSensor(1);
light.addSensor(2);
```

---

## `template <typename T> TransWatcher`

### 介绍

获取模拟信号传感器读数，并将这个读数作为用户指定函数的参数进行计算。支持 `T (int)` 型的用户函数（`T`为模板参数）。

### 继承关系

- 继承自`AnalogWatcher`
- 不可派生

### API

- `template <typename T> TransWatcher<T>::TransWatcher(const String& name, uint8_t pin, T (*func)(int))`

 初始化 （参数：名称，引脚编号，参数类型为`int`的用户函数）
 
- `template <typename T> Variant TransWatcher<T>::value() override`

 返回用户函数对传感器读数的转换结果

### 示例

```c++
float cel2fah(int celsius)
{
  return celsius * 1.8 + 32;
}

void setup()
{
  TransWatcher<float> fTempt("Fahrenheit", 0, cel2fah);
    
  // if enabled C++ 11, you can use lambda expression as well
  TransWatcher<int> light("Sunlight", 1, [](int v) {
    if (v < 200)
      return 0;
    else if (v < 500)
      return 1;
    else
      return 2;
  });

  // ...
}
```