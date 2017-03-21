A series of 16 16bit little endian unsigned numbers at $E020-$E03F, describing what parts of physical memory is mapped.    

| Address | Description |
|-|-|
|$E020|Memory Bank 0|
|$E022|Memory Bank 1|
|$E024|Memory Bank 2|
|$E026|Memory Bank 3|
|$E028|Memory Bank 4|
|$E02A|Memory Bank 5|
|$E02C|Memory Bank 6|
|$E02E|Memory Bank 7|
|$E030|Memory Bank 8|
|$E032|Memory Bank 9|
|$E034|Memory Bank 10|
|$E036|Memory Bank 11|
|$E038|Memory Bank 12|
|$E03A|Memory Bank 13|
|$E03C|Memory Bank 14|
|$E03E|Memory Bank 15|

Read: Get the current physical bank for the respective memory bank  
Write: Change what physical bank is mapped to the respective memory bank  

The default configuration of memory is set to a linear mapping of the bottom of physical memory. Bank 14 is essentially useless as the Devices Region cannot be masked away from view, due to the Memory Bank Mask and Bank Selector living inside.  

Refer to the Component Mapper page for a description of the Memory Bank Mask.