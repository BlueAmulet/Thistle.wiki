A time counting device used to retrieve the current Minecraft world time. Features two tick based timers and configurable IRQ/NMI.  

| Address | Description |
|-|-|
|$E050|Ticks|
|$E051|Seconds|
|$E052|Minutes|
|$E053|Hours|
|$E054|Days|
|$E055|Months|
|$E056|Years|
|$E058|Uptime (Ticks)|
|$E05A|Timer A|
|$E05C|Timer B|
|$E05E|IRQ Mask|
|$E05F|NMI Mask|

**Timers:**  
2 unsigned 16bit little endian tick based timers. The value written into this field will count down every tick until it hits zero, optionally firing an interrupt.  
Timer values get cached to ensure an accurate value is read from/written to the timer. Reading and writing operate on the same cached value.  
Read the low byte first or the high byte will be stale.  
Write the low byte first or broken data will be written into the timer. The new value is accepted when the high byte is written.  

**Interrupt Mask**  
[0000000**1**] Fire interrupt when Timer A hits 0  
[000000**1**0] Fire interrupt when Timer B hits 0  

World time and uptime fields are read only.  

All world time related fields are BCD encoded, Uptime and Timers are not BCD encoded.