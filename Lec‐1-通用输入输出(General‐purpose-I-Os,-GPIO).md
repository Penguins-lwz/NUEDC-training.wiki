# Lec‐1 通用输入输出(General-purpose I/Os, GPIO)

## 从参考手册开始
对任意除调试引脚、外部晶振引脚、启动模式选择引脚（**PB8**）外的引脚，均可用作通用输入输出引脚。

### 配置为输出模式 GPIO_Output 时
* **GPIO output level**：初始输出电平
    * **Low**: 默认输出低电平
    * **High**：默认输出高电平（未接上拉电阻的开漏输出时，为高阻态）
* **GPIO mode**: 输出类型
    * **Output Push Pull**：推挽输出，具有输出真高低电平（3.3V / 0V）的能力，通常选用此项
    * **Output Open Drain**：开漏输出，具有下拉总线（输出低电平）的能力，需带有上拉电阻可输出高电平
* **GPIO pull-up/pull-down**: 上下拉模式
    * **No pull-up and no pull-down**：无上下拉电阻，通常选用此项，必要时使用外部硬件上下拉
    * **Pull-up**：启用弱内部上拉电阻（约 40kOhm），不推荐使用
    * **Pull-down**：启用弱内部下拉电阻（约 40kOhm），不推荐使用
* **Maximum output speed**: 输出速度
    * **Low**：低速（2 MHz），输出电平无需快速跳变时选用，如控制 LED 或按键
    * **Medium**：中速（25 MHz），一般不使用
    * **High**：快速（50 MHz），输出电平需快速跳变时选用，如输出 PWM 波形或通信
    * **Very High**：高速（100 MHz），输出电平需高速跳变时选用，但需警惕带载能力是否充足
* **User Lable**：自定义引脚名称，需符合 C 语言语法

## 配置 CubeMX
* 右列 **Pinout view** 处，根据板载 LED 电气连接，单击相应引脚配置为 **GPIO_Output**
* 中列 **Configuration** 处，配置各引脚 **GPIO output level** 为 **High**, **User Label** 分别为 LED_R、LED_G、LED_B