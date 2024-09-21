# Welcome to the NUEDC-training wiki!

本系列 wiki 用于华中科技大学电工电子科技创新中心（HUST-STI）电赛测量方向培训。

## 写在前面
在开始前，我们认为你应当了解本教程的基本原则，包括：
* 你应当已经具有一定代码编写能力，具有编程思维，熟练掌握 C 语言语法
* STM32G474 具有丰富的外设资源与硬件计算能力，我们将只着重于电赛测量方向用到的外设，但也鼓励学有余力的同学继续深入学习其他外设，我们也将提供必要的技术支持
* 我们希望培养各位同学的自主学习能力，完成本教程的全部学习并不能解决所有问题，尤其是后期我们将要求实现主控芯片从 ST（意法半导体） 到 TI（德州仪器，电赛 2018 ~ 2027 年赞助商）的移植
* [官方手册](https://www.st.com.cn/zh/microcontrollers-microprocessors/stm32g474ve.html#documentation) 是学习 MCU 的精髓，[数据手册 DS12288](https://www.st.com.cn/resource/en/datasheet/stm32g474ve.pdf)、[参考手册 RM0440](https://www.st.com.cn/resource/en/reference_manual/rm0440-stm32g4-series-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)、[编程手册 PM0214](https://www.st.com.cn/resource/en/programming_manual/pm0214-stm32-cortexm4-mcus-and-mpus-programming-manual-stmicroelectronics.pdf) 是学习 MCU 的三大法宝，各位同学应当随时查阅、研读
* *不懂硬件的软件工程师不是好的软件工程师*，通过原理图了解开发板的电气连接是非常必要的（例如后续的板载 LED 与按键，自制/购买的开发板引脚可能不同）
* 软件工程师的两大困惑：*这代码怎么不能跑* 和 *这代码怎么能跑*，做好已确认可用代码的备份，不论是作为模板还是重新开始，都或许能在某时刻拯救你

鉴于 MCU 性能与 ST 库函数支持现状，我们选用 STM32G474 + CubeMX + HAL 库开发环境。但限于培训课时安排与电气学院课程安排，其他可供参考的视频教程有：
* [【江协科技】基于 STM32F103 的标准库](https://www.bilibili.com/video/BV1th411z7sn)，可用于了解 STM32 常用外设的基本理论，但代码配置不尽相同
* [【正点原子】基于 STM32F407 的标准库](https://www.bilibili.com/video/BV1Rx411R75t)，适配电气学院《微控制器原理及应用实验》用探索者 V3 开发板
* [【正点原子】基于 STM32F1/F4/F7/H7 的 HAL 库](https://www.bilibili.com/video/BV1bv4y1R7dp)，可用于了解 HAL 库的基本用法，但未使用 CubeMX 配置

应当指出，尽管 CubeMX + HAL 库开发环境在极大程度上减轻了开发负担，但掌握寄存器配置是软件工程师 Debug 时的必要本领。

## 本系列 wiki 索引
* [Lec‐0 软件环境配置](https://github.com/Penguins-lwz/NUEDC-training/wiki/Lec%E2%80%900-%E8%BD%AF%E4%BB%B6%E7%8E%AF%E5%A2%83%E9%85%8D%E7%BD%AE)
* [Lec‐1 通用输入输出(General‐purpose I Os, GPIO)](https://github.com/Penguins-lwz/NUEDC-training/wiki/Lec%E2%80%901-%E9%80%9A%E7%94%A8%E8%BE%93%E5%85%A5%E8%BE%93%E5%87%BA(General%E2%80%90purpose-I-Os,-GPIO))
