# Library Usage Tutorial

## Include Library
To Include the library in your project just write this line of code
```text
#include "aheap.h"
```

## Library Functions
**`malloc_int()`**: Use that function to make a malloc() easier and safety.
- To use it you need to make an **integer pointer**, **integer number** for the value of malloc and **string text** to make error message.
- To use the function :
`malloc_int(&your_pointer , your_integer_number_varibale , your_error_message_varibale);`

**`make_array()`**: To make an heap array
- To use it you need the same **integer pointer** you make it before, **integer number** for loop replay time and another **integer number** for multitype value.
- To use the function :
`make_array(&the_pointer , repaly_time_varibale , multitype_value_varibale);`

**`print_array()`** : To print the heap array
- To use it you need to the same **integer pointer** you make an array on it and an **integer varibale** for loop replay time
- To use the function :
`print_array(&the_pointer , replay_time_varibale);`

**`auto_free`**: For the secret free the heap 
- To use it just you need the same **pointer**
- To use the function : 
`auto_free(&the_pointer);`

## Compiling Code
You need the **GCC** compiler to Compiling
1. Open Terminal and write this command to check if the compiler installed :
```bash
gcc --version
```
- If the terminal return the **GCC** version that's mean it's installed, else you need to install it.
2. Do the compiling command :
```bash
gcc -o main main.c aheap.c
```