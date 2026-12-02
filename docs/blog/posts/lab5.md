---
date: 2026-12-02
categories:
  - 实验
---

# Lab 5：分支、循环与枚举

本次实验练习分段求值、逐个枚举、循环求和和字符处理。每段完整程序都可以单独编译运行。

<!-- more -->

## 第一部分：分段求值与枚举

### 1. 求分段函数的值（浮点数部分）

#### 题意

读入一个实数 `x`，用 `float` 保存 `x` 和 `y`，用 `if` 分支计算下表中的函数值。合法结果保留六位小数，越界输出 `Error`。

| `x` 的范围 | `y` |
| --- | --- |
| `0 ≤ x < 10` | `x` |
| `10 ≤ x < 20` | `x² + 1` |
| `20 ≤ x < 30` | `x³ + x² + 1` |

#### 思路

先判断 `x` 是否越界，再按 `10`、`20` 两个分界值从小到大判断。进入最后一个分支时，前面的条件都已经排除了，范围自然是 `20 ≤ x < 30`。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    float x, y;
    scanf("%f", &x);

    if (x < 0.0f || x >= 30.0f) {
        printf("Error\n");
        return 0;
    }

    if (x < 10.0f) {
        y = x;
    } else if (x < 20.0f) {
        float square = x * x;
        y = square + 1.0f;
    } else {
        float square = x * x;
        float cube = square * x;
        y = cube + square + 1.0f;
    }

    printf("%.6f\n", y);
    return 0;
}
```

#### 点评与易错点

- `10` 属于第二段，`20` 属于第三段，`30` 越界。
- `scanf` 读取 `float` 用 `%f`。输入 `12.1` 时，单精度运算的结果按六位小数输出为 `147.410004`。

### 2. 由四个数字组成三位数

#### 题意

用 `5`、`6`、`7`、`8` 组成各位数字互不相同的三位数。无输入，按从小到大的顺序每行输出一个数。

#### 思路

用三重循环依次枚举百位、十位和个位。三个数位两两不同才输出。外层先确定百位，内层再递增十位和个位，因此输出自然有序。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    for (int a = 5; a <= 8; a++) {
        for (int b = 5; b <= 8; b++) {
            for (int c = 5; c <= 8; c++) {
                if (a != b && a != c && b != c) {
                    printf("%d\n", a * 100 + b * 10 + c);
                }
            }
        }
    }

    return 0;
}
```

#### 点评与易错点

- 百位有 4 种选法，十位剩 3 种，个位剩 2 种，共输出 24 行。`567` 和 `576` 都要输出。
- 三对数位都要比较。只检查 `a != b && b != c` 会漏掉百位与个位相同的情况，例如 `565`。

### 3. 寻找所有的水仙花数

#### 题意

无输入。找出各位数字的立方和等于自身的三位数，按从小到大的顺序在一行输出，相邻两数用一个空格隔开。

#### 思路

枚举 `100` 到 `999`。用整数除法和取余取出三个数位，分别求立方，再把立方和与原数比较。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    int first = 1;

    for (int n = 100; n <= 999; n++) {
        int a = n / 100;
        int b = n / 10 % 10;
        int c = n % 10;

        if (a * a * a + b * b * b + c * c * c == n) {
            if (!first) {
                printf(" ");
            }
            printf("%d", n);
            first = 0;
        }
    }

    printf("\n");
    return 0;
}
```

#### 点评与易错点

- `n / 10` 去掉个位，再对 `10` 取余才得到十位。
- 结果依次为 `153 370 371 407`。用 `first` 控制空格，行首和行末都不会多出空格。

### 4. 寻找回文素数

#### 题意

无输入。在 `10 ≤ n < 10000` 内找出同时为回文数和素数的整数。结果从小到大输出在一行，数之间用一个空格隔开。

#### 思路

用临时变量逐位取出 `n` 的数字。把反转数乘 `10` 再加上新取出的数字，就能把这个数字接到末尾。反转数等于原数时，再从 `2` 开始试除。若 `n` 有一对因数，其中较小的一个一定满足 `d * d <= n`。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    int first = 1;

    for (int n = 10; n < 10000; n++) {
        int remaining = n;
        int reversed = 0;
        while (remaining > 0) {
            reversed = reversed * 10 + remaining % 10;
            remaining /= 10;
        }
        if (reversed != n) {
            continue;
        }

        int prime = 1;
        for (int d = 2; d * d <= n; d++) {
            if (n % d == 0) {
                prime = 0;
                break;
            }
        }

        if (prime) {
            if (!first) {
                printf(" ");
            }
            printf("%d", n);
            first = 0;
        }
    }

    printf("\n");
    return 0;
}
```

#### 点评与易错点

- 拆位时修改 `remaining`，保留 `n` 用来比较和试除。
- 试除条件包含等号。例如 `121` 是回文数，但能被 `11` 整除。

## 第二部分：条件判断与循环

### 1. 判断点是否在正方形内

#### 题意

读入点的整数坐标 `x`、`y`。若点位于四条边 `x = -2`、`x = 2`、`y = -2`、`y = 2` 围成的正方形内或边界上，输出 `Yes`，其余情况输出 `No`。

#### 思路

横坐标和纵坐标都必须属于闭区间 `[-2, 2]`。用 `&&` 同时检查四个条件。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    int x, y;
    scanf("%d %d", &x, &y);

    if (x >= -2 && x <= 2 && y >= -2 && y <= 2) {
        printf("Yes\n");
    } else {
        printf("No\n");
    }

    return 0;
}
```

#### 点评与易错点

- 顶点 `(-2, 2)` 也在边界上，应输出 `Yes`。
- C 中应把 `-2 <= x <= 2` 写成 `x >= -2 && x <= 2`。直接连写会先算 `-2 <= x`，再把得到的 `0` 或 `1` 与 `2` 比较。

### 2. 计算交错调和级数

#### 题意

读入 `n`，分别用 `for`、`while` 和 `do ... while` 计算 `1 - 1/2 + 1/3 - 1/4 + …` 的前 `n` 项和。合法范围为 `1 ≤ n ≤ 1000000`，越界时直接结束。三种结果按题目指定的前缀各输出一行，保留六位小数。

#### 思路

第 `i` 项的分母是 `i`，分子在 `1.0` 与 `-1.0` 之间交替。每次加入一项后改变分子的符号。开始下一种循环时，将分母、符号和累加值都恢复到初始状态。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    int n, i;
    double sum, sign;

    scanf("%d", &n);
    if (n < 1 || n > 1000000) {
        return 0;
    }

    sum = 0.0;
    sign = 1.0;
    for (i = 1; i <= n; i++) {
        sum += sign / i;
        sign = -sign;
    }
    printf("for:s3=%.6f\n", sum);

    sum = 0.0;
    sign = 1.0;
    i = 1;
    while (i <= n) {
        sum += sign / i;
        sign = -sign;
        i++;
    }
    printf("while:s3=%.6f\n", sum);

    sum = 0.0;
    sign = 1.0;
    i = 1;
    do {
        sum += sign / i;
        sign = -sign;
        i++;
    } while (i <= n);
    printf("do while:s3=%.6f\n", sum);

    return 0;
}
```

#### 点评与易错点

- `1 / 2` 是整数除法，结果为 `0`。这里把 `sign` 定义为 `double`，所以 `sign / i` 是浮点除法。
- `do ... while` 会先执行一次循环体，所以在三种循环之前统一检查 `n`。

### 3. 输入字符的识别

#### 题意

用 `getchar()` 逐个读入字符。遇到字符 `'0'` 立即结束。每个小写字母输出对应的大写字母，原本的大写字母输出 `UPPER`，其余字符输出 `OTHER`。每个结果单独占一行。

#### 思路

先判断是否读到了结束标志，再根据字符范围分类。在 ASCII 中，小写字母 `ch` 与 `'a'` 的距离，等于对应大写字母与 `'A'` 的距离。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    int ch = getchar();

    while (ch != '0' && ch != EOF) {
        if (ch >= 'a' && ch <= 'z') {
            printf("%c\n", ch - 'a' + 'A');
        } else if (ch >= 'A' && ch <= 'Z') {
            printf("UPPER\n");
        } else {
            printf("OTHER\n");
        }
        ch = getchar();
    }

    return 0;
}
```

#### 点评与易错点

- 空格也由 `getchar()` 读入，应输出 `OTHER`。第一个字符是 `'0'` 时没有输出。
- 用 `int` 接收 `getchar()` 的返回值，以便区分普通字符与文件结束标志 `EOF`。
- 若题面要求中文提示，将输出 `UPPER` 和 `OTHER` 的两行分别换成 `printf("'%c'已经是大写字母\n", ch);` 和 `printf("'%c'不是字母\n", ch);`，字符两侧保留英文单引号。

### 补充：求分段函数的值（整数部分）

#### 题意

整数版题单单独读入一个整数 `x`，按第一部分的分段函数求值。`x` 和 `y` 都使用 `int`，主体用 `switch` 实现。合法结果输出整数，越界输出 `Error`。

#### 思路

检查 `0 ≤ x < 30` 后，`x / 10` 只可能是 `0`、`1`、`2`，分别对应三个区间。

#### 参考代码

```c
#include <stdio.h>

int main(void) {
    int x, y = 0;
    scanf("%d", &x);

    if (x < 0 || x >= 30) {
        printf("Error\n");
        return 0;
    }

    switch (x / 10) {
        case 0:
            y = x;
            break;
        case 1:
            y = x * x + 1;
            break;
        case 2:
            y = x * x * x + x * x + 1;
            break;
    }

    printf("%d\n", y);
    return 0;
}
```

#### 点评与易错点

- 先检查范围。`-1 / 10` 的结果也是 `0`，如果直接按商分支，`-1` 就会被分到第一段。
- 各个 `case` 里的 `break` 使程序执行完当前一段后退出 `switch`。
