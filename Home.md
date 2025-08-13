Welcome to the ChatGPT wiki!
// api_table.c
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
const struct api_table API = {
    memcpy,   // 표준 라이브러리 심볼 주소가 링크 시점에 채워짐
    memset,
    printf
};