# mini_ringbuf
ANSI C 自研工业环形缓冲区，对标 lwrb；原生 SPSC 无锁，自研 MPMC+DMA 零拷贝 + 水位回调，兼容裸机 MCU/Linux 用户态 / Linux 内核，面向车载传感器数据流采集。
