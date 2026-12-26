# STM32G431 外设练习

两个基于 STM32G4 HAL 的独立练习，展示 GPIO 锁存输出与 74HC595 串行移位。仅包含应用层代码，需配合匹配的开发板和 HAL 工程。

## 01 · LED 顺序翻转

将 [led.c](led.c) 加入工程。配置 PC8 至 PC15 与 PD2 为推挽输出，确认 PD2 接锁存控制端。在 main.c 声明 `void LED_TEST(void);`，完成时钟和 GPIO 初始化后调用 `LED_TEST();`。该函数持续循环，每步间隔 100 ms，不会返回。

## 02 · 三位数码管

将 [seg.c](seg.c) 和 [seg.h](seg.h) 加入另一个工程，在主程序中包含 seg.h。PA1、PA2、PA3 分别接数据、锁存时钟、移位时钟。上电前请核对板卡接线与电平。

~~~c
SEG_Init();
while (1) {
    for (uint8_t i = 0; i < 10; ++i) {
        SEG_DisplayValue(i, i, i);
        HAL_Delay(1000);
    }
}
~~~

预期每秒从 000 到 999 依次切换相同数字。每个参数均为段码表下标，有效范围 0 至 16，16 表示熄灭。实际显示顺序需上板验证。
