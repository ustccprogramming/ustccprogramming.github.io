---
date: 2026-12-17
categories:
  - 实验
---

# Lab 11：指针、动态内存、链表与文件操作

本次实验分为两部分。第一部分练习用指针访问向量和矩阵、命令行参数与动态内存分配，以及单链表的尾插建表和文本文件读写；第二部分巩固动态内存分配与连续子数组遍历（含防整数溢出处理）。

<!-- more -->

## 第一部分：指针、动态内存与链表文件

### 1. 求两个向量的内积

#### 题意

给定维数 `n`（`1 ≤ n ≤ 50`）以及两个 `n` 维实数向量 `a`、`b`。编写函数用指针访问分量计算内积（函数体内不得使用下标运算符 `[]`），并在主函数中读入数据、调用该函数后保留 6 位小数输出，内积为 `0` 时输出 `0.000000`。

#### 思路

把两个数组的首地址用指针 `double *a` 和 `double *b` 传入函数 `dot_product`。在函数内通过指针偏移 `*(a + i)` 和 `*(b + i)` 取出第 `i` 个分量，相乘后累加即可，全程不出现 `[]`。

输出前如果结果的绝对值非常接近 `0`（例如遇到 `-0.0`），将其置为 `0.0`，以免输出 `-0.000000`。

#### 参考代码

```c
#include <math.h>
#include <stdio.h>

double dot_product(double *a, double *b, int n) {
    int i;
    double sum = 0.0;
    for (i = 0; i < n; i++) {
        sum += (*(a + i)) * (*(b + i));
    }
    return sum;
}

int main(void) {
    int n, i;
    double a[50], b[50], ans;

    scanf("%d", &n);
    for (i = 0; i < n; i++) {
        scanf("%lf", &a[i]);
    }
    for (i = 0; i < n; i++) {
        scanf("%lf", &b[i]);
    }

    ans = dot_product(a, b, n);
    if (fabs(ans) < 1e-9) {
        ans = 0.0;
    }
    printf("%.6f\n", ans);

    return 0;
}
```

#### 点评与易错点

- **函数参数与函数体内都不要使用 `[]`**，用 `double *a` 和 `*(a + i)` 来访问数组元素。
- 读入 `double` 类型必须使用 `%lf`，不能写成 `%f`。
- 如果有 `0.0 * (-1.0)` 之类的乘法，结果可能带有负号变成 `-0.0`，直接按 `%.6f` 输出会变成 `-0.000000`。输出前用 `if (fabs(ans) < 1e-9) ans = 0.0;` 统一成 `0.000000`。

### 2. 矩阵运算的查找与交换

#### 题意

输入一个 `n × n`（`3 ≤ n ≤ 50`）整数方阵，编写函数 `void min4Corner(int *address, int n)`，通过指针访问方阵元素，依次把最小元素放到左上、右上、左下、右下四个角：

- 每一步按从上到下、同行从左到右扫描整个方阵，跳过前面已经放好的角；
- 若最小值有多个，取扫描到的第一个；
- 将该元素与本步要处理的角上元素交换。

最后输出交换后的 `n × n` 方阵。

#### 思路

因为矩阵大小 `n` 是输入才确定的，而 `min4Corner` 的参数是一个一维指针 `int *address`，在主函数中用一维数组 `int mat[50 * 50]` 连续存放这 `n × n` 个整数（第 `i` 行第 `j` 列存在 `mat[i * n + j]` 中）。

在 `min4Corner` 中，四个角在一维数组里的下标依次是：

| 步数 | 角落位置 | 一维下标 |
| --- | --- | --- |
| 第 1 步 | 左上 `(0, 0)` | `0` |
| 第 2 步 | 右上 `(0, n - 1)` | `n - 1` |
| 第 3 步 | 左下 `(n - 1, 0)` | `(n - 1) * n` |
| 第 4 步 | 右下 `(n - 1, n - 1)` | `n * n - 1` |

第 `step` 步（`0` 到 `3`）从 `idx = 0` 扫描到 `n * n - 1`，跳过已经放好的角，通过 `*(address + idx)` 比较大小，找到第一个最小值的位置 `min_idx`，然后交换 `*(address + target)` 与 `*(address + min_idx)`。

#### 参考代码

```c
#include <stdio.h>

void min4Corner(int *address, int n) {
    int corners[4] = {0, n - 1, (n - 1) * n, n * n - 1};
    int total = n * n;
    int step, idx, k, target, min_idx, skip, tmp;

    for (step = 0; step < 4; step++) {
        target = corners[step];
        min_idx = -1;

        for (idx = 0; idx < total; idx++) {
            skip = 0;
            for (k = 0; k < step; k++) {
                if (idx == corners[k]) {
                    skip = 1;
                    break;
                }
            }
            if (skip) {
                continue;
            }
            if (min_idx == -1 || *(address + idx) < *(address + min_idx)) {
                min_idx = idx;
            }
        }

        tmp = *(address + target);
        *(address + target) = *(address + min_idx);
        *(address + min_idx) = tmp;
    }
}

int main(void) {
    int n, i, j;
    int mat[50 * 50];

    scanf("%d", &n);
    for (i = 0; i < n; i++) {
        for (j = 0; j < n; j++) {
            scanf("%d", &mat[i * n + j]);
        }
    }

    min4Corner(mat, n);

    for (i = 0; i < n; i++) {
        printf("%d", mat[i * n]);
        for (j = 1; j < n; j++) {
            printf(" %d", mat[i * n + j]);
        }
        printf("\n");
    }

    return 0;
}
```

#### 点评与易错点

- **不要定义成 `int mat[50][50]` 后再传给 `min4Corner(&mat[0][0], n)` 并按 `i * n + j` 访问。** 如果定义 `int mat[50][50]`，那么 `mat[1][0]` 实际上隔着 `50` 个 `int`（而不是 `n` 个），`n < 50` 时用 `*(address + i * n + j)` 会全部错位。用一维数组按 `i * n + j` 紧密存放最不容易出错。
- **必须“找一个、换一个”，不能一次性把四个最小元素同时找出来再交换。** 因为前一步交换会把角上原来的数换到矩阵中间，后续步骤扫描时就会遇到它。
- 找最小值时必须用严格小于 `<`（不能用 `<=`），这样遇到多个相同的最小值时才会保留最先扫描到的那一个。

### 3. 求一组数据的方差

#### 题意

读入 `n` 个实数，使用动态分配的 `double` 数组保存数据，计算总体方差 `∑(xᵢ - x̄)² / n` 并保留 6 位小数输出。程序同时支持两种输入方式：

- 若有命令行参数（`argc > 1`），从 `argv[1]` 开始读取各实数；
- 若无命令行参数，从标准输入先读入 `n`，再读入 `n` 个实数。

#### 思路

在 `main` 函数中通过 `argc > 1` 区分运行方式：命令行模式共有 `argc - 1` 个数，使用 `<stdlib.h>` 中的 `atof` 把 `argv[i + 1]` 转成 `double`；标准输入模式先读入 `n`，再用 `scanf("%lf", ...)` 读入每个数。两种方式都用 `malloc` 动态申请 `n * sizeof(double)` 的空间，共同调用 `variance(data, n)` 计算平均值与方差，最后用 `free(data)` 释放内存。

#### 参考代码

```c
#include <stdio.h>
#include <stdlib.h>

double variance(double *a, int n) {
    int i;
    double sum = 0.0, mean, sq_sum = 0.0, diff;

    for (i = 0; i < n; i++) {
        sum += a[i];
    }
    mean = sum / n;

    for (i = 0; i < n; i++) {
        diff = a[i] - mean;
        sq_sum += diff * diff;
    }
    return sq_sum / n;
}

int main(int argc, char *argv[]) {
    int n, i;
    double *data;

    if (argc > 1) {
        n = argc - 1;
        data = (double *)malloc(n * sizeof(double));
        if (data == NULL) {
            return 1;
        }
        for (i = 0; i < n; i++) {
            data[i] = atof(argv[i + 1]);
        }
    } else {
        scanf("%d", &n);
        data = (double *)malloc(n * sizeof(double));
        if (data == NULL) {
            return 1;
        }
        for (i = 0; i < n; i++) {
            scanf("%lf", &data[i]);
        }
    }

    printf("%.6f\n", variance(data, n));
    free(data);

    return 0;
}
```

#### 点评与易错点

- **题目求的是总体方差，平方和除以 `n`，不是除以 `n - 1`。** 当 `n = 1` 时直接得到 `0.000000`，如果误除以 `n - 1` 会发生除零错误。
- `argv[0]` 存放的是程序自身的名字，传入的实数参数从 `argv[1]` 开始，个数是 `argc - 1`。
- 使用 `malloc` 和 `free` 需要包含 `<stdlib.h>`；分配后检查 `data == NULL`，用完记得 `free(data)`。

### 4. 学生链表的保存与读取

#### 题意

从标准输入读入 `5` 位学生的姓名（1 至 59 字节无空白字符串，可含中文或英文字母）和整数年龄，用尾插法建立含 `5` 个结点的单链表；遍历链表将记录逐行写入当前目录下的 `students.txt`，关闭文件后重新打开，逐条读取并输出到标准输出。

#### 思路

1. **尾插法建表**：定义结构体 `struct Student`，包含 `name[64]`、`age` 和指向下一结点的指针 `next`。用 `head` 记录表头、`tail` 记录表尾。每次用 `malloc` 申请新结点并读入姓名和年龄，第一回令 `head = tail = node`，之后令 `tail->next = node; tail = node;`。
2. **写文件并释放链表**：用 `fopen("students.txt", "w")` 打开文件，从 `head` 开始遍历链表并用 `fprintf(fp, "%s %d\n", cur->name, cur->age)` 写入，随后 `fclose(fp)` 关闭文件，并逐个释放链表结点。
3. **重开文件读取**：用 `fopen("students.txt", "r")` 重新打开文件，循环用 `fscanf(fp, "%s %d", name, &age) == 2` 读取每条记录并打印，最后关闭文件。

#### 参考代码

```c
#include <stdio.h>
#include <stdlib.h>

struct Student {
    char name[64];
    int age;
    struct Student *next;
};

int main(void) {
    struct Student *head = NULL, *tail = NULL;
    struct Student *node, *cur, *next;
    FILE *fp;
    char name[64];
    int age, i;

    for (i = 0; i < 5; i++) {
        node = (struct Student *)malloc(sizeof(struct Student));
        if (node == NULL) {
            return 1;
        }
        scanf("%s %d", node->name, &node->age);
        node->next = NULL;

        if (head == NULL) {
            head = node;
            tail = node;
        } else {
            tail->next = node;
            tail = node;
        }
    }

    fp = fopen("students.txt", "w");
    if (fp == NULL) {
        return 1;
    }
    cur = head;
    while (cur != NULL) {
        fprintf(fp, "%s %d\n", cur->name, cur->age);
        cur = cur->next;
    }
    fclose(fp);

    while (head != NULL) {
        next = head->next;
        free(head);
        head = next;
    }

    fp = fopen("students.txt", "r");
    if (fp == NULL) {
        return 1;
    }
    while (fscanf(fp, "%s %d", name, &age) == 2) {
        printf("%s %d\n", name, age);
    }
    fclose(fp);

    return 0;
}
```

#### 点评与易错点

- **写完文件必须先 `fclose(fp)`，再重新 `fopen("students.txt", "r")`。** 不关闭文件时写入的内容可能还在缓冲区里，没有真正落盘。
- **使用尾插法而非头插法。** 题目要求按原顺序保存和输出，头插法会让链表顺序颠倒。
- 姓名最多 `59` 个字节（含中文 UTF-8 多字节字符），字符数组至少应开到 `60` 字节以上，这里开 `char name[64]` 足够安全。
- 循环读取文件时建议用 `while (fscanf(fp, "%s %d", name, &age) == 2)`（成功读到两项），比判断 `feof(fp)` 更可靠，不会在文件末尾多输出一次重复内容。

## 第二部分：动态字符串与子数组查找

### 1. 取字符串的子串

#### 题意

第一行输入一个长度 `1` 到 `1000`、可能包含空格的 ASCII 字符串 `str`，第二行输入两个整数 `m` 和 `n`。编写函数在动态分配的内存中提取 `str` 从第 `m` 个到第 `n` 个字符（从 `1` 开始编号，含两端）并返回指针；若不满足 `1 ≤ m ≤ n ≤ strlen(str)` 则返回 `NULL`。主函数输出提取结果（或 `NULL`），并在合法时释放内存。

#### 思路

因为第一行字符串**可以包含空格**，不能用 `scanf("%s", str)`（遇到空格就会停下），而要用 `fgets` 读入整行，并把行末的换行符 `'\n'`（或 `'\r'`）去掉。

在 `substr` 函数中先求字符串长度 `len`，如果 `m < 1 || n < m || n > len`，直接返回 `NULL`。范围合法时，子串长度为 `sub_len = n - m + 1`，用 `malloc` 申请 `sub_len + 1` 个字节，将 `str[m - 1]` 到 `str[n - 1]` 依次复制进去并在末尾补 `'\0'`，返回指针。

#### 参考代码

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

char *substr(char *str, int m, int n) {
    int len = strlen(str);
    int sub_len, i;
    char *res;

    if (m < 1 || n < m || n > len) {
        return NULL;
    }

    sub_len = n - m + 1;
    res = (char *)malloc((sub_len + 1) * sizeof(char));
    if (res == NULL) {
        return NULL;
    }

    for (i = 0; i < sub_len; i++) {
        res[i] = str[m - 1 + i];
    }
    res[sub_len] = '\0';

    return res;
}

int main(void) {
    char str[1005];
    char *sub;
    int m, n, len;

    fgets(str, sizeof(str), stdin);
    len = strlen(str);
    while (len > 0 && (str[len - 1] == '\n' || str[len - 1] == '\r')) {
        str[len - 1] = '\0';
        len--;
    }

    scanf("%d %d", &m, &n);

    sub = substr(str, m, n);
    if (sub == NULL) {
        printf("NULL\n");
    } else {
        printf("%s\n", sub);
        free(sub);
    }

    return 0;
}
```

#### 点评与易错点

- **字符串里可能有空格，千万不能用 `scanf("%s", str)`。** 使用 `fgets` 读入整行后，只删掉末尾的换行符 `'\n'` 和回车符 `'\r'`，中间和末尾原有的空格都会完整保留。
- **题目位置从 1 开始，C 字符串下标从 0 开始。** 第 `m` 个字符的下标是 `m - 1`，申请空间时别忘了多留 `1` 个字节存放 `'\0'`。
- **要先判断 `m < 1 || n < m || n > len`，再计算 `n - m + 1`。** 因为 `m`、`n` 的绝对值可能高达 `10⁹`，若先算 `n - m + 1`，遇到很大和很小的非法范围会发生整数溢出。
- 不能在函数里定义一个局部字符数组然后 `return` 它的地址，局部数组在函数结束时就会失效，必须使用 `malloc` 动态分配，并在主函数打印完后 `free`。

### 2. 子数组的查找

#### 题意

输入整数 `n`（`4 ≤ n ≤ 100000`）和 `n` 个整数（每个整数绝对值不超过 `10⁹`）。编写函数求所有由相邻 `3` 个元素组成的子数组的元素和，返回元素和最大的子数组的起始下标（从 `0` 开始）；若有多个并列最大，返回起始下标最小的一个。

#### 思路

依次枚举每个合法起始下标 `i`（`0` 到 `n - 3`），计算 `a[i] + a[i + 1] + a[i + 2]`。先用第一个子数组 `[0, 2]` 的和初始化 `max_sum`（`best_idx = 0`），后面只有当新的和**严格大于** `max_sum` 时才更新 `max_sum` 和 `best_idx`，这样并列最大时自然会保留最早出现的最小下标。

#### 参考代码

```c
#include <stdio.h>
#include <stdlib.h>

int max_subarray_start(int *a, int n) {
    int i, best_idx = 0;
    long long max_sum = (long long)a[0] + a[1] + a[2];
    long long sum;

    for (i = 1; i <= n - 3; i++) {
        sum = (long long)a[i] + a[i + 1] + a[i + 2];
        if (sum > max_sum) {
            max_sum = sum;
            best_idx = i;
        }
    }

    return best_idx;
}

int main(void) {
    int n, i;
    int *a;

    scanf("%d", &n);

    a = (int *)malloc(n * sizeof(int));
    if (a == NULL) {
        return 1;
    }
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    printf("%d\n", max_subarray_start(a, n));
    free(a);

    return 0;
}
```

#### 点评与易错点

- **三个 `int` 相加会溢出！** 每个元素的绝对值最大为 `10⁹`，三个元素之和可达 `±3 × 10⁹`，超过了 32 位 `int` 的最大值（约 `2.14 × 10⁹`）。求和时必须先强制转换为 `long long`（写成 `(long long)a[i] + a[i + 1] + a[i + 2]`），不能等三个 `int` 加完溢出后再赋给 `long long`。
- **不要把 `max_sum` 初始值设为 `0`。** 如果数组里的数都是负数，最大子数组和也是负数，初值设为 `0` 会导致 `sum > max_sum` 永远不成立。直接用第一个子数组的和初始化最稳妥。
- 数组长度最大为 `100000`，用 `malloc` 动态分配（或定义成全局数组）可以避免把大数组开在局部栈上带来风险。
