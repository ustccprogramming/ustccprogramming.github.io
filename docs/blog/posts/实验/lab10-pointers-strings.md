---
date: 2026-12-15
categories:
  - 实验
---

# Lab 10：函数、指针与字符串处理

本次实验用函数处理重复字符和子串，用指针转置矩阵，再练习分句倒装、数字提取和最长单词查找。每段 C 代码可单独编译运行。

<!-- more -->

## 1. P128 T12：重复字符处理

用 `i` 记录一段相同字符的起点，`j` 停在这段字符之后。连续出现的次数为 `j - i`，只有次数大于 1 时才输出次数。

```c
#include <stdio.h>

void string_filter(char s[]) {
    int i = 0;
    while (s[i] != '\0') {
        int j = i + 1;
        while (s[j] == s[i]) {
            j++;
        }
        if (j - i > 1) {
            printf("%d", j - i);
        }
        putchar(s[i]);
        i = j;
    }
    putchar('\n');
}

int main(void) {
    char s[31];
    scanf("%30s", s);
    string_filter(s);
    return 0;
}
```

## 2. P128 T13：子串查找

从每个可能的起点比较 `m` 个字符，其中 `m` 是子串长度。每次只把起点后移一位，这样在 `abababa` 中查找 `aba` 时，就能依次找到下标 `0`、`2`、`4`。

```c
#include <stdio.h>
#include <string.h>

int udf_substr(char str[], char substr[]) {
    int n = strlen(str), m = strlen(substr);
    int count = 0;

    for (int i = 0; i + m <= n; i++) {
        if (strncmp(str + i, substr, m) == 0) {
            count++;
        }
    }
    return count;
}

int main(void) {
    char str[201], substr[201];
    scanf("%200s%200s", str, substr);
    printf("%d\n", udf_substr(str, substr));
    return 0;
}
```

## 3. P172 T2：用指针完成矩阵的转置

只遍历主对角线上方的元素。用两个指针分别指向 `a[i][j]` 和 `a[j][i]`，交换它们指向的值，每对元素恰好交换一次。

```c
#include <stdio.h>

int main(void) {
    int a[3][3];

    for (int i = 0; i < 3; i++) {
        for (int j = 0; j < 3; j++) {
            scanf("%d", &a[i][j]);
        }
    }

    for (int i = 0; i < 3; i++) {
        for (int j = i + 1; j < 3; j++) {
            int *p = &a[i][j];
            int *q = &a[j][i];
            int temp = *p;
            *p = *q;
            *q = temp;
        }
    }

    for (int i = 0; i < 3; i++) {
        printf("%d %d %d\n", a[i][0], a[i][1], a[i][2]);
    }
    return 0;
}
```

## 4. P172 T3：含标点语句的单词逆序输出

用 `part` 记录各分句的起始位置，用 `sep` 依次保存标点和紧跟的空格。输出时从后往前取分句，分句中的单词也从后往前取，分隔符则从前往后取。

例如，`Hi,Tom! How are you?` 的三个分隔符依次是逗号、感叹号加空格、问号，所以结果为 `you are How,Tom! Hi?`。

```c
#include <stdio.h>
#include <string.h>

void print_reverse(char s[]) {
    char *word[101];
    int n = 0;
    char *p = strtok(s, " ");
    while (p != NULL) {
        word[n++] = p;
        p = strtok(NULL, " ");
    }

    for (int i = n - 1; i >= 0; i--) {
        printf("%s", word[i]);
        if (i > 0) {
            putchar(' ');
        }
    }
}

int main(void) {
    char s[203], sep[101][3] = {0};
    char *part[101];
    int n = 0;

    fgets(s, sizeof s, stdin);
    s[strcspn(s, "\r\n")] = '\0';

    char *p = s;
    while (*p != '\0') {
        part[n] = p;
        p += strcspn(p, ",?.!");
        if (*p != '\0') {
            sep[n][0] = *p;
            *p = '\0';
            p++;
            if (*p == ' ') {
                sep[n][1] = ' ';
                p++;
            }
        }
        n++;
    }

    for (int i = 0; i < n; i++) {
        print_reverse(part[n - 1 - i]);
        printf("%s", sep[i]);
    }
    putchar('\n');
    return 0;
}
```

## 5. P172 T4：字符串中数字的提取

逐段扫描连续的数字，长度至少为 2 时才把这一段追加到结果串。直接复制字符可以保留 `007` 中的两个前导零。从第二段开始，先追加一个逗号。

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main(void) {
    char s[203], result[201] = "";
    int i = 0, count = 0;
    fgets(s, sizeof s, stdin);

    while (s[i] != '\0') {
        if (!isdigit(s[i])) {
            i++;
            continue;
        }

        int start = i;
        while (isdigit(s[i])) {
            i++;
        }
        if (i - start >= 2) {
            if (count > 0) {
                strcat(result, ",");
            }
            strncat(result, s + start, i - start);
            count++;
        }
    }

    printf("%d\n", count);
    if (count > 0) {
        puts(result);
    }
    return 0;
}
```

## 6. P172 T8：寻找长度最长的单词

`fgets` 向长度为 201 的数组中最多读入 200 个字符。每遇到一个连续的字母串，就把它的长度与当前最大长度比较。只在更长时更新记录，等长时便保留最早出现的单词。

```c
#include <stdio.h>
#include <ctype.h>

int main(void) {
    char s[201];
    int i = 0, best = 0, max_len = 0;
    fgets(s, sizeof s, stdin);

    while (s[i] != '\0') {
        if (!isalpha(s[i])) {
            i++;
            continue;
        }

        int start = i;
        while (isalpha(s[i])) {
            i++;
        }
        if (i - start > max_len) {
            best = start;
            max_len = i - start;
        }
    }

    s[best + max_len] = '\0';
    puts(s + best);
    return 0;
}
```
