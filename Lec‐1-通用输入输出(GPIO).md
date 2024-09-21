# Lec‐1 通用输入输出(GPIO)

## 基础知识

### 配置篇：CubeMX
对任意除调试引脚、外部晶振引脚、启动模式选择引脚（**PB8**）外的引脚，均可用作通用输入输出引脚。

#### 配置为输出模式 GPIO_Output 时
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

## 任务一：流水灯 (Lv.1)
实现板载 LED 灯 RGB 三色交替循环点亮，每个颜色持续 500ms。

### 配置篇：CubeMX
* 右列 **Pinout view** 处，根据板载 LED 电气连接，单击相应引脚配置为 **GPIO_Output**
* 中列 **Configuration** 处，配置各引脚 **GPIO output level** 为 **High**，并自定义引脚名称（如 LED_R、LED_G、LED_B）

### 代码篇：Keil5

* 修改 gpio.h 文件
```
/* USER CODE BEGIN Private defines */
/* 定义点灯语句 */
#define LED_R_On		HAL_GPIO_WritePin(LED_R_GPIO_Port, LED_R_Pin, GPIO_PIN_RESET)
#define LED_G_On		HAL_GPIO_WritePin(LED_G_GPIO_Port, LED_G_Pin, GPIO_PIN_RESET)
#define LED_B_On		HAL_GPIO_WritePin(LED_B_GPIO_Port, LED_B_Pin, GPIO_PIN_RESET)

/* 定义熄灯语句 */
#define LED_R_Off		HAL_GPIO_WritePin(LED_R_GPIO_Port, LED_R_Pin, GPIO_PIN_SET)
#define LED_G_Off		HAL_GPIO_WritePin(LED_G_GPIO_Port, LED_G_Pin, GPIO_PIN_SET)
#define LED_B_Off		HAL_GPIO_WritePin(LED_B_GPIO_Port, LED_B_Pin, GPIO_PIN_SET)

/* 定义切换语句 */
#define LED_R_Toggle	HAL_GPIO_TogglePin(LED_R_GPIO_Port, LED_R_Pin)
#define LED_G_Toggle	HAL_GPIO_TogglePin(LED_G_GPIO_Port, LED_G_Pin)
#define LED_B_Toggle	HAL_GPIO_TogglePin(LED_B_GPIO_Port, LED_B_Pin)

/* USER CODE END Private defines */
```


