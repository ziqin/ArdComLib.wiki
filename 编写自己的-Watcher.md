ArdComLib 提供了 [[DigitalWatcher|Classes-Reference#digitalwatcher]]、[[AnalogWatcher|Classes-Reference#analogwatcher]]、[[AverageWatcher|Classes-Reference#averagewatcher]]、[[MultiWatcher|Classes-Reference#multiwatcher]]、[[TransWatcher|Classes-Reference#template-typename-t-transwatcher]] 类来满足读取一般的传感器数据的需要。然而，它们尚不能处理各式各样的传感器。例如，`DigitalWatcher`能够处理的是仅有`HIGH`和`LOW`两种读数值的传感器，而时下的许多传感器常常采用一串特定的数字信号序列来表述其读数，这种情况无法用`DigitalWatcher`来处理。另一方面，我们往往能够找到处理这些较复杂传感器的开源代码库，但是直接在 sketch 中编写调用库输出其读数的代码又会扰乱 ArdComLib 的工作秩序，并且会使代码缺乏条理性。要解决这一问题，一种行之有效的方法便是编写自己的 Watcher 派生类，将传感器读数操作包装在其中，使得它可以与 ArdComLib 协调工作。

## 示例：编写 TemWatcher

下面我们以编写从 DHT11 传感器读取气温的 TemWatcher 类为例，介绍如何编写自己的 Watcher 派生类。

需要说明的是，在 ArdComLib 的设计中，Watcher 并非与传感器等同的概念，它对应的是一项监测数据。尽管一个 DHT11 传感器可以同时读取气温和湿度，但我们通常需要编写两个不同的 Watcher 来分别获取这两项不同的数据。

### 一、创建文件

1. 从 ArdComLib 的`example/MyWatcher`目录下复制`MyWatcher.h`到当前 sketch 文件（`*.ino`）所在的项目目录中。
2. 将文件名由`MyWatcher.h`改为`TemWatcher.h`。
3. 用 Arduino IDE 重新打开 sketch 文件，此时同目录下的`TemWatcher.h`也会在 Arduino IDE 中打开。
4. 将`TemWatcher.h`中所有的`MyWatcher`改为`TemWatcher`，包括宏定义、类名称、构造函数处。（不妨利用文本编辑器的批量替换功能来完成。）

完成后，我们就有了这样一个文件：

```c++
#ifndef TemWatcher_h
#define TemWatcher_h

#include <Watcher.h>

class TemWatcher: public ACL::Watcher {
public:
    TemWatcher(const String& name):
        ACL::Watcher(name)
    {
        // 在这里编写初始化代码
    }

    ACL::Variant value() override
    {
        // 在这里编写读数和数值处理代码
        // 把要返回的内容写在 ACL::Variant() 里
        // 若获取数据的过程中遇到错误，则返回 ACL::Variant(ACL::null)
        return ACL::Variant();
    }

private:
    // 可以在这里编写 TemWatcher 实例所需的变量等
};

#endif
```

### 二、引入库

在 Internet 上我们可以找到不少用于读取 DHT11 传感器的库。这里我们以 [GitHub.com/addalton](https://github.com/adalton/arduino/tree/master/projects/Dht11_Library) 提供的为例。

1. 下载安装好上述 DHT11 库后，Arduino IDE 的 `libraries` 目录应该有这样的结构：

        libraries
         ├─ ArdComLib
         ├─ ArduinoJson
         └─ Dht11 
             ├─ Dht11.cpp
             └─ Dht11.h

2. 在`TemWatcher.h`中引入`Dht11.h`，像这样：

 ```c++
 #ifndef TemWatcher_h
 #define TemWatcher_h
 
 #include <Watcher.h>
 #include <Dht11.h>
 
 // ...
 ```
 
3. 在 sketch 文件中引入`Dht11.h`和`TemWatcher.h`

 ```c++
 // temperature.ino
 
 #include <ArdComLib.h>
 #include <ArduinoJson.h>
 #include <Dht11.h>
 #include "TemWatcher.h"
 ```
 
 （在此我们又一次引入了`Dht11.h`，这种做法与标准 C++ 中的有所不同。之所以要这么做，是因为 Arduino IDE 搜索头文件和连接目标程序时的行为比较奇葩，只有在 sketch 文件引入，它才会到相应的目录中搜索。）
 
### 三、实现功能

1. 在构造函数`TemWatcher()`中添加一个参数（`uint8_t pin`）表示 DHT11 传感器传输数据所用的引脚的编号。
2. 在`private`部分定义一个`Dht11`，并在构造函数处用`pin`参数初始化它。
3. 重载`value()`函数，参照 [Dht11 库提供的示例](https://github.com/adalton/arduino/blob/master/projects/Dht11_Library/TempHumidity.cpp)，在`value()`中编写读取传感器数据的代码。将读数结果放在`ACL::Variant()`中返回，比如`return ACL::Variant(dht11Sensor.getTemperature());`。如果读数过程中遇到了异常情况，则返回`ACL::Variant(ACL::null)`。

示例：

```c++
#ifndef TemWatcher_h
#define TemWatcher_h

#include <Watcher.h>
#include <Dht11.h>

class TemWatcher: public ACL::Watcher {
public:
    TemWatcher(const String& name, uint8_t pin):
        ACL::Watcher(name),
        dht11Sensor(pin)
    {}

    ACL::Variant value() override
    {
        switch (dht11Sensor.read()) {
            case Dht11::OK:
                return ACL::Variant(dht11Sensor.getTemperature());
            default:
                return ACL::Variant(ACL::null);
        }
    }

private:
    Dht11 dht11Sensor;
};

#endif
```

### 四、在 sketch 中使用自己的 Watcher

示例：

```c++
// temperature.ino

#include <ArdComLib.h>
#include <ArduinoJson.h>
#include <Dht11.h>
#include "TemWatcher.h"

void setup()
{
  TemWatcher tem("Temperature", 7);

  Messenger pi(9600, 5000);
  pi.addWatcher(&tem);

  pi.work();
}

void loop() {}
```