---
name: tc-cpp-style
description: 唐超 (tc) 的 C++ 编码风格，只适用于唐超从 0 到 1 新开发、由其负责维护的 C++ 功能或模块；修改项目中已有的功能和模块时沿用原有风格，不使用本风格（除非唐超明确该模块今后由其单独负责，并确认后才可整体改风格）。在任意项目中新写这类 C++ 代码时使用——包括类、函数、头文件 (.hpp)、main() 入口，以及 ROS 2 节点 (rclcpp) 等。命名规则遵循 ROS 2 官方约定（类/类型 CamelCase、函数/变量 snake_case、成员变量末尾下划线、模板参数 XxxT、enum class 成员 CamelCase）；缩进与排版遵循个人风格：4 空格缩进、Allman 花括号、访问修饰符在类内缩进、构造函数初始化列表与签名同一行、指针/引用的 * 与 & 贴变量名 (int *ptr、int &value)、int main (int argc, char *argv[])。
---

# 唐超 (tc) 的 C++ 编码风格

## 0. 适用范围（先判断再动手）

本风格**不是**对所有 C++ 代码一律生效，按下面的规则判断：

1. **从 0 到 1 新开发的功能或模块 → 使用本风格。** 在任意项目中，唐超新开发一个
   功能或模块时，这个模块由唐超负责开发和维护，代码按本风格写。
2. **修改项目中已存在的功能或模块 → 沿用原有风格。** 参照该模块现有代码和项目规范
   （如 `.clang-format`、代码规范文档）书写，不引入本风格，不顺手改格式。
3. **已有模块转为唐超单独负责 → 先确认，再改风格。** 若唐超告知某个已有模块今后由其
   单独负责和维护，先询问是否将整个模块改为本风格；得到明确确认后才可整体修改，
   未确认前仍按第 2 条处理。整体改风格的提交应与功能改动分开。

判断不清（例如在已有模块里新增文件、或不确定模块归属）时，先问唐超，不要自行选定。

若项目的格式化门禁（如 pre-commit 中的 clang-format）覆盖了新模块所在路径，会把
本风格改写回项目风格。此时向唐超指出冲突，并说明可选做法（例如为该模块放置独立的
`.clang-format`）；不要用 `--no-verify` 等方式绕过门禁。

本风格是**两部分的组合**——一句话概括：**名字按 ROS 2 写，缩进按你写。**

- **命名规则 → ROS 2 官方约定**（见第 3 节）：类、函数、变量、成员、模板参数等的
  命名，参照 ROS 2 (rclcpp) 源码，例如
  `/opt/ros/humble/include/rclcpp/rclcpp/timer.hpp`。
- **缩进与排版 → 个人风格**（见第 2 节）：缩进、花括号、访问修饰符位置、指针/引用
  写法等，样例基准文件
  `/home/tangchao/ros2_project/chapt3_ws/src/example_topic_rclcpp/src/topic_publisher_01.cpp`。

> ROS 2 的 **API 用法**（继承 `rclcpp::Node`、`SharedPtr` 成员、`RCLCPP_*` 日志、
> `init`/`spin`/`shutdown` 流程）在 ROS 2 项目中照常适用；非 ROS 2 项目忽略这部分即可。
> 命名与排版规则在第 0 节适用范围内的任何 C++ 项目中都适用。

---

## 风格速览

**命名遵循 ROS 2 官方约定（见第 3 节）。** 排版方面，让代码成为「tc 风格」的标志性
特征：

1. **4 空格缩进**，绝不用 Tab。
2. **Allman 花括号**——每个左花括号 `{` 都独占一行（类、函数、`main`、控制流都一样）。
3. **访问修饰符缩进**：`public:`/`private:` 在类内缩进 4 空格；成员和方法再缩进
   4 空格（共 8 空格）。
4. **构造函数初始化列表与签名同一行**：`TopicPublisher01(std::string name) : Node(name)`。
5. **指针 / 引用的 `*`、`&` 贴变量名**：`int *ptr`、`int &value`、`char *argv[]`。
6. **`main` 写法**：`int main (int argc, char *argv[])`——`main` 后有一个空格。
7. **按「功能单元」空行**（详见第 8 节）：一行就能完成的功能，写完空一行；多行才能
   完成的功能，内部不空行、整段之后再空行。

## 1. 语言与文件基础

- **自研 SDK（Software Development Kit，软件开发工具包）现阶段统一使用 C++11。**
  除非唐超明确调整，公共头文件、实现、示例和自研测试代码都按 C++11 编写。
  优先选用直观、易读的写法，不使用 C++14 或 C++17 才引入的特性，如
  `std::make_unique`、`std::optional`、`std::string_view`、结构化绑定和 `[[nodiscard]]`。
  验证兼容性时显式使用 C++11 编译库和调用示例，避免编译器默认的更高标准掩盖问题。
  如果依赖要求更高的标准，说明冲突并提供兼容方案，不自动提高 SDK 的编译标准。
- **其他模块**遵循用户指定的标准和已有目标的构建要求。新模块没有兼容性约束时
  默认 C++17。工具链或调用方要求兼容 C++11 时选 C++11。
  若要求同时兼容两个标准，分别用 C++11 和 C++17 编译验证。
- **CUDA（Compute Unified Device Architecture，统一计算设备架构）。** [`nvcc` 默认跟随宿主编译器](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#supported-c-dialects)。
  同时核对编译器和所用库的最低标准。例如 [CUDA 核心计算库 3.0](https://github.com/NVIDIA/cccl/releases/tag/v3.0.0)
  中的 Thrust 和 libcu++ 要求至少 C++17。用 CMake 构建混合目标时，分别明确
  `CXX_STANDARD` 和 `CUDA_STANDARD`，并启用对应的 `*_STANDARD_REQUIRED` 防止静默降级。
- 优先使用 `auto`、智能指针 (`std::make_shared`)、`std::bind`/lambda
  作回调、范围 `for`、`nullptr`。
- **文件名**：`snake_case`（下划线小写）。源文件 `.cpp`，头文件 `.hpp`。
- **许可证头 (license header)**：不使用——tc 的学习代码不写许可证头，不要添加。
- 日志 / 字符串字面量里可以用中文（例如 `"%s节点已经启动"`）。

## 2. 排版（遵循个人风格）

- **缩进：4 空格，不用 Tab。**
- **花括号：Allman 风格。** 类、结构体、函数、方法、`main`、命名空间、控制流
  (`if`/`for`/`while`/`switch`) 的左花括号都独占一行。
- **访问修饰符** (`public:` / `private:` / `protected:`) 在类内缩进 **4 空格**；
  类的成员和方法缩进 **8 空格**。
- **构造函数初始化列表**：`: Base(args)` 与构造函数签名保持**同一行**；函数体的
  `{` 放到下一行。
- **指针 / 引用**：`*` 和 `&` 贴着**变量名**写，而不是类型——
  `int *ptr`、`int &value`、`char *argv[]`、`const std::string &name`。
- **`main` 签名**：`int main (int argc, char *argv[])`——`main` 后有一个空格。
- **空行按「功能单元」分组**，不是按行机械空行：一行即完成的功能之后空一行；多行
  才能完成的功能内部不空行。详见第 8 节。

## 3. 命名（遵循 ROS 2 官方约定）

命名规则参照 ROS 2 (rclcpp) 源码。下表的依据可以在
`/opt/ros/humble/include/rclcpp/rclcpp/timer.hpp` 等头文件中直接看到。

| 实体 | 约定 | ROS 2 实例 |
|---|---|---|
| 类 / 结构体 | `CamelCase`（大驼峰，即 PascalCase） | `TimerBase`、`WallTimer`、`GenericTimer` |
| 类型别名 (using / typedef) | `CamelCase` | `SharedPtr`、`UniquePtr`、`VoidCallbackType` |
| 模板参数 | `CamelCase`，通常以 `T` 结尾 | `MessageT`、`AllocatorT`、`CallbackT`、`NodeT` |
| `enum class` 枚举值 | `CamelCase`（**不是**全大写） | `MutuallyExclusive`、`Reentrant`、`Enable` |
| 函数 / 方法 | `snake_case`（下划线小写） | `create_publisher()`、`get_logger()`、`execute_callback()` |
| 布尔查询方法 | `is_` / `has_` 前缀 | `is_ready()`、`is_canceled()`、`is_steady()` |
| 变量 / 函数参数 | `snake_case` | `period`、`callback`、`in_use_state` |
| 成员变量 | `snake_case_`（**末尾下划线**） | `clock_`、`callback_`、`timer_handle_` |
| 命名空间 | `snake_case` | `rclcpp`、`rclcpp::function_traits` |
| 宏 / C 级常量 | `ALL_CAPS`（全大写下划线） | `RCLCPP_INFO`、`RCL_RET_OK` |

要点提醒：

- **函数和方法一律 `snake_case`**——这是 ROS 2 风格的显著特征（例如
  `time_until_trigger()`、`exchange_in_use_by_wait_set_state()`）。
- **成员变量一律加末尾下划线**：`publisher_`、`count_`、`timer_`。
- 注意区分两类「枚举 / 常量」：C++ 的 `enum class` 枚举值用 `CamelCase`；而来自 C 层
  (rcl / rmw) 的宏常量用 `ALL_CAPS`，例如 `RCL_STEADY_TIME`。

## 4. include 顺序

标准库 / 第三方库头文件在前，ROS / 项目头文件在后，中间空一行：

```cpp
#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"
```

## 5. 头文件 (.hpp)

- 用**头文件保护宏** (include guard)，不用 `#pragma once`：全大写路径，包名与文件名
  之间用双下划线，末尾再加一个下划线。
- **命名空间内容要缩进** 4 空格（个人风格）：

```cpp
#ifndef EXAMPLE_TOPIC__TOPIC_PUBLISHER_01_HPP_
#define EXAMPLE_TOPIC__TOPIC_PUBLISHER_01_HPP_

#include "rclcpp/rclcpp.hpp"

namespace example_topic
{

    class TopicPublisher01 : public rclcpp::Node
    {
        public:

            TopicPublisher01(std::string name);
            ~TopicPublisher01() = default;

        private:

            /*  */

    };

}  // namespace example_topic

#endif  // EXAMPLE_TOPIC__TOPIC_PUBLISHER_01_HPP_
```

## 6. ROS 2 节点写法（在 ROS 2 项目中适用）

- 继承 `rclcpp::Node`；在初始化列表里把节点名传给 `Node(...)`。
- 实体存为带末尾下划线的 `SharedPtr` 成员：
  `rclcpp::Publisher<T>::SharedPtr publisher_;`、
  `rclcpp::TimerBase::SharedPtr timer_;`。
- 用 `this->create_publisher<>()`、`create_subscription<>()`、
  `create_wall_timer()` 等创建实体。
- 用 `RCLCPP_INFO/WARN/ERROR(this->get_logger(), ...)` 打日志，不用 `std::cout`。
- 标准 `main`：`init` → `spin(std::make_shared<NodeType>(...))` → `shutdown`。

## 7. 注释

- **单行代码的注释用 `//`。** 给某一行（或某条语句）加说明，一律用 `//`，
  **不要**用 `/* ... */` 去注释单行。
- **`/* ... */` 只用于一整段 / 一个函数级别的代码。** 描述一个函数、一大段逻辑
  时才用块注释 `/* ... */`。
- 空白区段里放 `/*  */` 占位是可以的。
- 注释要解释**为什么**，而不是显而易见的**做了什么**。

## 8. 空行与功能分组（按 feature 分组）

用空行按「功能单元」来分组代码，而**不是**按单条语句机械地空行：

- **一行就能完成一个功能** → 写完这一行后**空一行**，再写下一个功能。例如 `main` 里
  `init` / 创建节点 / `spin` / `shutdown` 各是一行独立功能，彼此之间都空一行。
- **需要多行才能完成一个功能**（一个 `if` 块、一组紧密相关的连续语句等） → 这几行
  之间**不空行**，让它们成为一个紧凑的整体；整个功能块结束后再空一行，与下一个功能
  分隔。

一句话：**空行分隔的是「功能」，不是「行」。** 功能内部保持紧凑，功能与功能之间用
空行隔开。

```cpp
void TopicSubscribe01::command_callback(const std_msgs::msg::String::SharedPtr msg)
{
    double speed = 0.0f;

    // 多行才能完成的一个功能：if 块内部不空行，作为一个整体
    if (msg->data == "forward")
    {
        speed = 0.2f;
    }

    RCLCPP_INFO(this->get_logger(), "收到[%s]指令，发送速度 %f", msg->data.c_str(), speed);
}
```

---

## 标准模板（照这个形状写）

一个完整的发布者 (publisher)。**命名是 ROS 2 风格**（类 `CamelCase`、方法
`snake_case`、成员末尾下划线），**排版是个人风格**（4 空格缩进、缩进的
`public:`/`private:`、与签名同一行的初始化列表、Allman 花括号、指针/引用贴变量名、
`main` 的写法）。

```cpp
#include <chrono>

#include "rclcpp/rclcpp.hpp"
#include "std_msgs/msg/string.hpp"

class TopicPublisher01 : public rclcpp::Node
{
    public:

        TopicPublisher01(std::string name) : Node(name)
        {
            RCLCPP_INFO(this->get_logger(), "%s节点已经启动", name.c_str());

            publisher_ = this->create_publisher<std_msgs::msg::String>("chatter", 10);

            timer_ = this->create_wall_timer(
                std::chrono::milliseconds(500), std::bind(&TopicPublisher01::timer_callback, this));
        }

        ~TopicPublisher01() = default;

    private:

        void timer_callback()
        {
            auto message = std_msgs::msg::String();
            message.data = "Hello, world! " + std::to_string(count_++);

            RCLCPP_INFO(this->get_logger(), "发布消息：%s", message.data.c_str());

            publisher_->publish(message);
        }

        rclcpp::Publisher<std_msgs::msg::String>::SharedPtr publisher_;
        rclcpp::TimerBase::SharedPtr timer_;
        size_t count_ = 0;
};

int main (int argc, char *argv[])
{
    rclcpp::init(argc, argv);

    auto node = std::make_shared<TopicPublisher01>("topic_publisher_01");

    rclcpp::spin(node);

    rclcpp::shutdown();

    return 0;
}
```
