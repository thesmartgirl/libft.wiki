void *s:

    This is a pointer to the memory area that you want to fill.
    The void * type is a generic pointer type in C. It can point to any data type (e.g., int, char, float, structures, etc.).
    Using void * allows memset to be used with any type of data, making the function very flexible.
    Since void * does not specify a particular data type, the function can handle memory regions of any type without requiring type casting when you call memset.