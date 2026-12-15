---
date: 2026-12-15
categories:
  - 实验
---

# Lab 7：插入排序、二分查找、字符串与背包问题

本次实验共五题，最后一题为选做题。每段 C 代码可单独编译运行。

<!-- more -->

## 1. 插入排序与二分查找

每读入一个数，就把前面比它大的数依次右移，再将它插入空出的位置。查询时，在左闭右开区间 `[left, right)` 内查找第一个大于或等于 `x` 的数。遇到相等的数时仍向左查找，这样就能找到第一次出现的下标。

```c
#include <stdio.h>

int main(void) {
    int a[20], x;

    for (int i = 0; i < 20; i++) {
        scanf("%d", &x);
        int j = i;
        while (j > 0 && a[j - 1] > x) {
            a[j] = a[j - 1];
            j--;
        }
        a[j] = x;
    }

    for (int i = 0; i < 20; i++) {
        printf("%d%c", a[i], (i + 1) % 5 == 0 ? '\n' : ' ');
    }

    for (int i = 0; i < 3; i++) {
        scanf("%d", &x);
        int left = 0, right = 20;
        while (left < right) {
            int mid = (left + right) / 2;
            if (a[mid] < x) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }
        if (left < 20 && a[left] == x) {
            printf("%d\n", left);
        } else {
            puts("Not found");
        }
    }
    return 0;
}
```

## 2. 数字替换与字符串逆序

用 `fgets` 读入整行，保留行首和行尾的空格。`strcspn` 求出换行符之前的字符数。替换数字后，先输出整行，再从最后一个字符向前输出。

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char s[203];

    for (int line = 0; line < 3; line++) {
        fgets(s, sizeof s, stdin);
        int n = strcspn(s, "\r\n");
        s[n] = '\0';

        for (int i = 0; i < n; i++) {
            if (s[i] >= '0' && s[i] <= '9') {
                s[i] = '*';
            }
        }

        puts(s);
        for (int i = n - 1; i >= 0; i--) {
            putchar(s[i]);
        }
        putchar('\n');
    }
    return 0;
}
```

## 3. 判断 C 标识符是否合法

先检查前六个字符是否为 `000000`。其余字符串的首字符只能是字母或下划线，从第二个字符起还允许数字。按题意，`int` 和 `while` 也输出 `YES`。

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main(void) {
    char s[33];

    while (scanf("%32s", s) == 1) {
        if (strncmp(s, "000000", 6) == 0) {
            break;
        }

        int valid = isalpha(s[0]) || s[0] == '_';
        for (int i = 1; s[i] != '\0'; i++) {
            if (!isalnum(s[i]) && s[i] != '_') {
                valid = 0;
                break;
            }
        }
        puts(valid ? "YES" : "NO");
    }
    return 0;
}
```

## 4. 0-1 背包的两种贪心策略

用 `order` 保存物品在输入数组中的下标，排序时只交换下标。第一轮比较价值，第二轮用交叉乘法比较单位重量价值。由于重量均为正，比较 `v[a] / w[a]` 和 `v[b] / w[b]` 等价于比较 `v[a] * w[b]` 和 `v[b] * w[a]`。两者相等时，编号小的排在前面。

每轮都从容量 `x` 开始，按顺序装入能放下的物品。先用 `chosen` 记录装入顺序，算出总价值和件数后再输出明细。

```c
#include <stdio.h>

int main(void) {
    int n, x, id[10], w[10], v[10];
    scanf("%d%d", &n, &x);
    for (int i = 0; i < n; i++) {
        scanf("%d%d%d", &id[i], &w[i], &v[i]);
    }

    for (int mode = 0; mode < 2; mode++) {
        int order[10], chosen[10];
        for (int i = 0; i < n; i++) {
            order[i] = i;
        }

        for (int i = 0; i < n - 1; i++) {
            for (int j = i + 1; j < n; j++) {
                int a = order[i], b = order[j];
                int left = v[a], right = v[b];
                if (mode == 1) {
                    left *= w[b];
                    right *= w[a];
                }
                if (left < right || (left == right && id[a] > id[b])) {
                    order[i] = b;
                    order[j] = a;
                }
            }
        }

        int remain = x, sum = 0, k = 0;
        for (int i = 0; i < n; i++) {
            int a = order[i];
            if (w[a] <= remain) {
                remain -= w[a];
                sum += v[a];
                chosen[k++] = a;
            }
        }

        printf("%d %d\n", sum, k);
        for (int i = 0; i < k; i++) {
            int a = chosen[i];
            printf("%d %d %d\n", id[a], w[a], v[a]);
        }
    }
    return 0;
}
```

## 5. 部分背包（选做）

沿用上一题按单位重量价值排序的方法。每次取物品重量和剩余容量中较小的值，按取用的重量计算价值。用 `double` 累加，输出时再统一保留两位小数。

```c
#include <stdio.h>

int main(void) {
    int n, x, id[10], w[10], v[10], order[10];
    scanf("%d%d", &n, &x);
    for (int i = 0; i < n; i++) {
        scanf("%d%d%d", &id[i], &w[i], &v[i]);
        order[i] = i;
    }

    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            int a = order[i], b = order[j];
            int left = v[a] * w[b], right = v[b] * w[a];
            if (left < right || (left == right && id[a] > id[b])) {
                order[i] = b;
                order[j] = a;
            }
        }
    }

    int k = 0, weight[10];
    double value[10], sum = 0;
    while (k < n && x > 0) {
        int a = order[k];
        weight[k] = w[a] < x ? w[a] : x;
        value[k] = (double)v[a] * weight[k] / w[a];
        sum += value[k];
        x -= weight[k];
        k++;
    }

    printf("%.2f %d\n", sum, k);
    for (int i = 0; i < k; i++) {
        printf("%d %.2f %.2f\n", id[order[i]], (double)weight[i], value[i]);
    }
    return 0;
}
```
