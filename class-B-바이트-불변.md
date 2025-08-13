


## code

 api_table.c
#include <stddef.h>
#include <string.h>
#include <stdio.h>

typedef void *(*fp_memcpy)(void*, const void*, size_t);
typedef void *(*fp_memset)(void*, int, size_t);
typedef int   (*fp_printf)(const char*, ...);

struct api_table {
    fp_memcpy memcpy_;
    fp_memset memset_;
    fp_printf printf_;
};

__attribute__((section("API_TABLE")))


‘’‘

