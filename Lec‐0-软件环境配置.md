# Lec‐0 软件环境配置

## 写在前面
在开始前，我们认为读者已经完成软硬件准备工作，包括：
* [STM32G474VET6 开发板](https://item.taobao.com/item.htm?id=774519107363)（仅为样板，建议自行制作）及其下载器（如 [DAP-Link](https://item.taobao.com/item.htm?id=675067753017) 或 [ST-Link](https://detail.tmall.com/item.htm?id=558866168716)）的购置
* [Keil MDK-ARM V5.40](https://www.keil.com/demo/eval/arm.htm) 的安装及其破解（使用 [keygen.exe](https://github.com/Penguins-lwz/NUEDC-training) 获得至 2032 年许可证）
* [STM32CubeMX V6.12.1](https://www.st.com.cn/content/st_com/zh/stm32cubemx.html)（或更高版本）的安装与登录
* 上位机 [VOFA+](https://www.vofa.plus) 的安装

## 从 CubeMX 开始
* 右列 **Manage software installations** 处，单击 **INSTALL / REMOVE** 选项，在弹出的窗口中安装 STM32G4 系列软件支持包后关闭弹出的窗口
* 中列 **New Project** 处，单击 **ACCESS TO MCU SELECTOR** 选项，在弹出的窗口中左上角 **Commercial Part Number** 处搜索 **G474VET6**，在列表选定后单击右上角 **Start Project** 选项

### *欢迎进入配置界面！*

### 在 **Pinout & Configuration** 栏目下
* 配置调试接口：左列 **System Core - SYS** 处，配置 **Debug** 为 **Serial Wire**
* 配置外部时钟源：左列 **System Core - RCC** 处，配置 **High Speed Clock (HSE)** 为 **Crystal / Ceramic Resonator**
* *注意：我们无需使用低速外部时钟 (LSE)，对于前述开发板购买链接，即使带有低速晶振也无需配置*
* *注意：完成上述两步后，右侧 **Pinout view** 处将有两个调试引脚 **PA13 & PA14**、两个晶振引脚 **PF0 & PF1** 亮起，无需也不可更改*

### 在 **Clock Configuration** 栏目下
* 配置外部时钟源：设置 **HSE** 的输入频率为板载晶振频率（对于自制开发板，推荐使用 24MHz 晶振）
* 配置锁相环信号源：设置 **PLL Source Mux** 为 **HSE**
* 配置系统主频：设置 **HCLK (MHz)** 为 **170**，CubeMX 将自动计算其他参数

### 在 **Project Manager** 栏目下

#### 在 **Project** 栏目下
* 配置工程名称：在 **Project Name** 处自定义工程名称（为便于建立工程模板，推荐使用 Project 等通用命名）
* 配置工程路径：在 **Project Location** 处自定义工程路径（如需更改）
* 配置集成开发环境：配置 **Toolchain / IDE** 为 **MDK-ARM V5.32**

#### 在 **Code Generator** 栏目下
* 配置库导入方式：配置 **STM32Cube MCU packages and embedded software packs** 为 **Copy only the necessary library files**
* 配置文件生成方式：勾选 **Generated files** 下的 **Generate peripheral initialzation as a pair of '.c/.h' files per peripheral**

### 生成代码
* 单击右上角 **GENERATE CODE** 选项，在弹出的窗口中单击 **Open Project** 选项
* *注意：在后续已有模板修改 CubeMX 配置时，此处应单击 **Close** 选项，以避免重复开启工程*

### *欢迎进入代码界面！*
