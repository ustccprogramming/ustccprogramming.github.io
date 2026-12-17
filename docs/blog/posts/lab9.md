---
date: 2026-12-17
categories:
  - 实验
---

# Lab 9：数组应用、函数封装与预处理宏

本次实验分为两部分。第一部分练习一维数组在筛法求素数、约瑟夫环模拟以及菜单驱动数组操作（排序、逆置、循环移位）中的应用；第二部分练习含参宏的定义与括号规范，以及用函数对前缀码序列进行译码。

<!-- more -->

## 第一部分：数组与函数

### 1. 筛法求素数

#### 题意

输入整数 `n`（`n ≥ 2`），用埃拉托斯特尼筛法找出 `2` 到 `n`（含 `n`）之间的所有素数。输出一行，按从小到大的顺序打印这些素数，相邻数字用一个空格分隔。

#### 思路

用数组 `is_prime` 记录每个整数的状态，初始时把 `2` 到 `n` 都标记为 `1`（候选素数）。

从 `p = 2` 开始依次检查到 `√n`（写作 `p <= n / p`）。如果 `p` 仍是候选素数，说明它没有被更小的素数筛去，本身就是素数，于是把它从 `2 * p` 开始、不超过 `n` 的所有倍数都标记为 `0`（合数）。筛选结束后，从小到大输出所有仍为 `1` 的下标即可。

#### 参考代码

```c
#include <stdio.h>

int is_prime[1000005] = {0};

int main(void) {
    int n, i, p, m;
    int first = 1;

    scanf("%d", &n);

    for (i = 2; i <= n; i++) {
        is_prime[i] = 1;
    }

    for (p = 2; p <= n / p; p++) {
        if (is_prime[p] == 1) {
            for (m = 2 * p; m <= n; m += p) {
                is_prime[m] = 0;
            }
        }
    }

    for (i = 2; i <= n; i++) {
        if (is_prime[i] == 1) {
            if (first == 0) {
                printf(" ");
            }
            printf("%d", i);
            first = 0;
        }
    }
    printf("\n");

    return 0;
}
```

#### 点评与易错点

- **外层循环条件建议写 `p <= n / p`，不要写 `p * p <= n`。** 当 `n` 较大时，`p * p` 存在有符号整数溢出的风险；改用除法既没有溢出问题，也不需要调用 `sqrt`。
- **规模较大的数组建议定义在 `main` 函数外部（全局数组）。** 如果把很大的数组直接定义在函数内部，可能会超过默认的栈空间限制。
- 注意内层循环从 `2 * p` 开始标记倍数，不能把 `p` 本身也标成合数。
- 输出时相邻数字之间只能有一个空格，行末不能有多余空格。用 `first` 标记控制是否在数字前打印空格是最稳妥的做法。

### 2. 约瑟夫环

#### 题意

`n` 个人围成一圈，顺时针编号为 `1` 到 `n`。从 `1` 号开始顺时针从 `1` 报数，报到 `k` 的人出圈，由下一位仍在圈中的人重新从 `1` 开始报数，直到圈中只剩最后一人。要求用数组模拟报数和出圈过程，输出最后留下的人的原始编号。

#### 思路

用数组 `out` 记录每个人是否已经出圈（`0` 表示仍在圈中，`1` 表示已出圈），下标 `0` 到 `n - 1` 对应编号 `1` 到 `n`。

维护当前在圈人数 `remaining`、当前位置下标 `idx` 以及当前报数值 `count`。只要 `remaining > 1`，就不断顺时针移动 `idx = (idx + 1) % n`：如果当前位置的人还在圈中（`out[idx] == 0`），就让 `count` 加 `1`；当 `count == k` 时标记此人出圈、`remaining` 减 `1` 并把 `count` 清零。循环结束时，唯一 `out[i] == 0` 的位置对应的 `i + 1` 就是答案。

#### 参考代码

```c
#include <stdio.h>

int out[100005] = {0};

int main(void) {
    int n, k, i;
    int remaining, idx, count;

    scanf("%d %d", &n, &k);

    remaining = n;
    idx = 0;
    count = 0;

    while (remaining > 1) {
        if (out[idx] == 0) {
            count++;
            if (count == k) {
                out[idx] = 1;
                remaining--;
                count = 0;
            }
        }
        idx = (idx + 1) % n;
    }

    for (i = 0; i < n; i++) {
        if (out[i] == 0) {
            printf("%d\n", i + 1);
            break;
        }
    }

    return 0;
}
```

#### 点评与易错点

- **不要忘记跳过已经出圈的人。** 只有 `out[idx] == 0` 时才报数；已出圈的位置只移动下标，不增加 `count`。
- **数组下标与人员编号相差 1。** 下标从 `0` 开始，顺时针移动到下一位是 `(idx + 1) % n`，而最终输出编号时要写 `i + 1`。
- **注意 `n = 1` 和 `k = 1` 的边界情况。** 当 `n = 1` 时 `while (remaining > 1)` 不执行，直接输出 `1`；当 `k = 1` 时依次出圈 `1` 到 `n - 1` 号，最终输出 `n`。

### 3. 数组操作菜单

#### 题意

编写一个菜单驱动的 C 程序，对一个长度为 `10` 的整型数组执行操作。程序启动时先输出一次规定格式的菜单，之后循环读入菜单指令：

- `1`：调用 `FillArray` 生成 `10` 个 `100～200` 的伪随机整数覆盖当前数组（必须在 `FillArray` 前原样放置题目给出的 `GenerateNumber` 函数）；
- `2`：调用 `Sort` 将数组从小到大排序；
- `3`：调用 `Reverse` 将数组元素顺序逆置；
- `4 m`：调用 `LeftRotate` 将数组循环左移 `m` 位（`m ≥ 0`），返回 `0`；
- `5 m`：调用 `RightRotate` 将数组循环右移 `m` 位（`m ≥ 0`），返回 `0`；
- `0`：直接退出程序。

每次执行编号为 `1～5` 的操作后，输出一行操作后的 `10` 个整数（相邻整数以单个空格分隔）。

#### 思路

按题面要求实现五个函数，并保持函数原型与题目完全一致：

1. **`FillArray`**：按 `i = 0` 到 `n - 1` 的顺序依次调用 `GenerateNumber()` 赋值。
2. **`Sort`**：这里使用直接插入排序（也可选用其他排序算法），每次把 `a[i]` 插入前面已经排好序的 `a[0..i - 1]` 中。
3. **`Reverse`**：用首尾双指针 `left` 和 `right` 从两端向中间交换元素，直到相遇。
4. **`LeftRotate` / `RightRotate`**：先执行 `m = m % n` 把超出数组长度的旋转次数化简，再把“左旋 1 位”或“右旋 1 位”的过程重复 `m` 次：
   - 左旋 1 位：先暂存 `a[0]`，再把 `a[1]..a[n - 1]` 整体前移一位，最后把暂存的值放到 `a[n - 1]`；
   - 右旋 1 位：先暂存 `a[n - 1]`，再把 `a[0]..a[n - 2]` 整体后移一位，最后把暂存的值放到 `a[0]`。

#### 参考代码

```c
#include <stdio.h>

#define N 10

/* 每次调用返回一个 100～200 之间的伪随机整数 */
int GenerateNumber(void)
{
    static unsigned long state = 1UL;

    state = (25173UL * state + 13849UL) % 65536UL;

    return 100 + (int)(state % 101UL);
}

void FillArray(int a[], int n) {
    int i;
    for (i = 0; i < n; i++) {
        a[i] = GenerateNumber();
    }
}

void Sort(int a[], int n) {
    int i, j, key;
    for (i = 1; i < n; i++) {
        key = a[i];
        j = i - 1;
        while (j >= 0 && a[j] > key) {
            a[j + 1] = a[j];
            j--;
        }
        a[j + 1] = key;
    }
}

void Reverse(int a[], int n) {
    int left = 0, right = n - 1, tmp;
    while (left < right) {
        tmp = a[left];
        a[left] = a[right];
        a[right] = tmp;
        left++;
        right--;
    }
}

int LeftRotate(int a[], int n, int m) {
    int i, k, first;
    m = m % n;
    for (k = 0; k < m; k++) {
        first = a[0];
        for (i = 0; i < n - 1; i++) {
            a[i] = a[i + 1];
        }
        a[n - 1] = first;
    }
    return 0;
}

int RightRotate(int a[], int n, int m) {
    int i, k, last;
    m = m % n;
    for (k = 0; k < m; k++) {
        last = a[n - 1];
        for (i = n - 1; i > 0; i--) {
            a[i] = a[i - 1];
        }
        a[0] = last;
    }
    return 0;
}

void PrintArray(int a[], int n) {
    int i;
    printf("%d", a[0]);
    for (i = 1; i < n; i++) {
        printf(" %d", a[i]);
    }
    printf("\n");
}

int main(void) {
    int a[N] = {0};
    int choice, m;

    printf("1. 生成数组\n");
    printf("2. 排序\n");
    printf("3. 逆置\n");
    printf("4. 左旋\n");
    printf("5. 右旋\n");
    printf("0. 退出\n");

    while (scanf("%d", &choice) == 1 && choice != 0) {
        if (choice == 1) {
            FillArray(a, N);
        } else if (choice == 2) {
            Sort(a, N);
        } else if (choice == 3) {
            Reverse(a, N);
        } else if (choice == 4) {
            scanf("%d", &m);
            LeftRotate(a, N, m);
        } else if (choice == 5) {
            scanf("%d", &m);
            RightRotate(a, N, m);
        }
        PrintArray(a, N);
    }

    return 0;
}
```

#### 点评与易错点

- **菜单只在程序启动时输出一次。** 不要把菜单打印放进 `while` 循环里，否则每条指令后都会多出六行菜单；注意数字后是一个英文句号和一个空格（如 `1. 生成数组`）。
- **不得修改 `GenerateNumber` 的内部实现和调用顺序。** `state` 是函数内的静态局部变量，每次调用都会接着上次的状态继续生成；如果自己额外调用一次或改用 `rand()`，生成的数组就会和标准输出不一致。
- **右旋移动元素时必须从后往前搬运（`i = n - 1` 递减到 `1`）。** 如果从前往后写 `a[i + 1] = a[i]`，会把前面尚未搬运的值全部覆盖掉。
- **旋转前别忘了 `m = m % n`。** 这样既能直接处理 `m = 0`（循环 `0` 次），也能把 `m >= n` 的无效整圈旋转化简。
- 选择 `0` 时直接退出程序，不再输出数组或其他提示文字。

## 第二部分：含参宏与字符串译码

### 1. 含参宏

#### 题意

定义两个含参宏：

1. `SQUARE(x)`：计算 `x²`；
2. `F(x, y)`：计算 `x² + xy + y²`，且两个平方项必须通过调用 `SQUARE` 宏实现。

输入两个整数 `a`、`b`（`-5 ≤ a, b ≤ 5`），依次输出 `F(a, b)`、`F(a + b, a - b)` 和 `F(F(a, b), a - b)` 的值，各占一行。

#### 思路

预处理宏在编译前做直接的文本替换，因此每个参数出现的位置以及整个宏替换体都要加上圆括号：

- `#define SQUARE(x) ((x) * (x))`
- `#define F(x, y) (SQUARE(x) + ((x) * (y)) + SQUARE(y))`

加上足够括号后，传入 `a + b`、`a - b` 这样的复合表达式，或者嵌套调用 `F(F(a, b), a - b)`，都不会因为运算符优先级改变而算错。

#### 参考代码

```c
#include <stdio.h>

#define SQUARE(x) ((x) * (x))
#define F(x, y) (SQUARE(x) + ((x) * (y)) + SQUARE(y))

int main(void) {
    int a, b;

    scanf("%d %d", &a, &b);

    printf("%d\n", F(a, b));
    printf("%d\n", F(a + b, a - b));
    printf("%d\n", F(F(a, b), a - b));

    return 0;
}
```

#### 点评与易错点

- **参数和宏体两处括号缺一不可**：若把 `SQUARE(x)` 写成 `x * x`，那么 `SQUARE(a + b)` 会被直接替换成 `a + b * a + b`；若最外层不加括号，`2 * F(a, b)` 等外部运算也会出错。
- `#define` 末尾**不要写分号**，否则展开到 `printf` 参数里会出现语法错误。
- 本题传入宏的都是纯算术表达式；平时编程需要注意，带自增/自减的表达式（如 `SQUARE(i++)`）传入宏会被求值两次，应当改用函数。

### 2. 字符串译码

#### 题意

按指定前缀码表 `a: 1`、`b: 01`、`c: 001`，编写函数对输入的一串 `0`/`1` 字符序列进行译码，输出译码后的小写字母串。

#### 思路

前缀码保证没有任何一个码字是另一个码字的前缀，因此从左到右扫描字符串，每次匹配到的编码都是唯一的：

- 若当前字符为 `'1'`，译出 `'a'`，下标向后移动 `1` 位；
- 若连续两位为 `"01"`，译出 `'b'`，下标向后移动 `2` 位；
- 若连续三位为 `"001"`，译出 `'c'`，下标向后移动 `3` 位。

把译码过程写成函数 `decode(char s[], char out[])`，循环结束后在 `out` 末尾补上字符串结束符 `'\0'`。

#### 参考代码

```c
#include <stdio.h>

char src[100005] = {0};
char dst[100005] = {0};

void decode(char s[], char out[]) {
    int i = 0, j = 0;

    while (s[i] != '\0') {
        if (s[i] == '1') {
            out[j] = 'a';
            j++;
            i += 1;
        } else if (s[i] == '0' && s[i + 1] == '1') {
            out[j] = 'b';
            j++;
            i += 2;
        } else if (s[i] == '0' && s[i + 1] == '0' && s[i + 2] == '1') {
            out[j] = 'c';
            j++;
            i += 3;
        } else {
            break;
        }
    }
    out[j] = '\0';
}

int main(void) {
    scanf("%s", src);

    decode(src, dst);
    printf("%s\n", dst);

    return 0;
}
```

#### 点评与易错点

- **译码结束后不要忘记补 `out[j] = '\0'`。** 没有结束符的字符串传给 `printf("%s\n", dst)` 会继续向后读取垃圾内存。
- **注意逻辑与 `&&` 的短路特性。** 当 `s[i] == '0'` 时，`s[i + 1]` 至少是结束符 `'\0'`，可以安全判断；只有当 `s[i + 1] == '0'` 时才会接着判断 `s[i + 2]`，不会越出字符串末尾。
- 不要忘了输入是一个由字符 `'0'` 和 `'1'` 组成的字符串，判断条件必须加单引号（如 `s[i] == '1'`），不能写成数字 `1`。
