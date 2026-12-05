[English](README.md) | [简体中文](README.zh-CN.md)

# LD06 雷达视图 v1.0

可选板端插件。管理器中点击安装后将经过 SHA256 与 Perl 语法校验的采集助手安装到 `/userdata/bin/tspi-ld06-helper.pl`，并 `chmod 700`。无需编译 SDK。

UART3 `/dev/ttyS3`，230400 波特率，8N1。LD06 5V 接排针 4、GND 接 6、TX 接 10、PWM 接 GND。LD06 页面接收扫描数据，不发送雷达控制指令。

开始采集前关闭其他占用同一串口的程序，或暂停原 LD06 / LCD 监控，结束后恢复。关闭采集会恢复串口参数。ADB 失联后，心跳超时会释放串口。

支持 CRC8 验证、显示半径 1 / 2 / 3 / 6 / 12 米、信号强度过滤、导出当前点云 CSV（`angle_deg`、`distance_m`、`confidence`）。显示量程不是精度保证。

使用下载包手动安装：将 `ld06-helper.pl` 传到板端临时目录，执行 `perl -c` 校验后放到 `/userdata/bin/tspi-ld06-helper.pl` 并 `chmod 700`。建议直接在管理器使用安装按钮完成校验。
