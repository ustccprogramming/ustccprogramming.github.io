---
date: 2026-12-02
categories:
  - 实验
---

# Lab 8：函数、结构体与字符串

本次实验用自定义函数实现时间调整、数值计算和字符串处理，补充题练习结构体数组与子串匹配。每段参考程序都可以单独编译运行。

<!-- more -->

## 第一部分：函数练习

### 1. 24 小时制时间的调整

#### 题意

用 `struct Time` 保存时、分、秒。每读到一组非法时间就输出 `Error` 并继续读，直到读到合法的初始时间。之后每读到一个非零偏移秒数，就按 `HH:MM:SS HH:MM:SS` 输出初始时间和调整结果。偏移量的绝对值不超过 `1000000000`，时间按 24 小时循环，读到 `0` 时结束。合法性检查和时间调整各写一个函数。

#### 思路

把时间换算成从午夜开始的秒数，加上偏移量后对 `86400` 取余。如果余数为负，就加上一整天的秒数。再用整数除法和取余把秒数拆成时、分、秒。

#### 参考代码

```c
#include <stdio.h>

struct Time {
    int hours;
    int minutes;
    int seconds;
};

int isValidTime(struct Time t) {
    return t.hours >= 0 && t.hours < 24 &&
           t.minutes >= 0 && t.minutes < 60 &&
           t.seconds >= 0 && t.seconds < 60;
}

struct Time adjustTime(struct Time t, int offset) {
    int total = t.hours * 3600 + t.minutes * 60 + t.seconds;
    total = (total + offset) % 86400;
    if (total < 0) {
        total += 86400;
    }

    t.hours = total / 3600;
    t.minutes = total / 60 % 60;
    t.seconds = total % 60;
    return t;
}

int main() {
    struct Time initial;
    int offset;

    scanf("%d %d %d", &initial.hours, &initial.minutes, &initial.seconds);
    while (!isValidTime(initial)) {
        printf("Error\n");
        scanf("%d %d %d", &initial.hours, &initial.minutes, &initial.seconds);
    }

    while (scanf("%d", &offset) == 1 && offset != 0) {
        struct Time result = adjustTime(initial, offset);
        printf("%02d:%02d:%02d %02d:%02d:%02d\n",
               initial.hours, initial.minutes, initial.seconds,
               result.hours, result.minutes, result.seconds);
    }

    return 0;
}
```

#### 点评与易错点

- 每次调整都调用 `adjustTime(initial, offset)`。例如从 `00:00:00` 依次偏移 `1` 秒、`-1` 秒，结果分别为 `00:00:01` 和 `23:59:59`。
- `%02d` 将不足两位的数在左侧补 `0`。

### 2. 求最大公约数与最小公倍数

#### 题意

输入两个不超过 `1000000000` 的正整数，调用两个函数分别求最大公约数和最小公倍数，在一行内依次输出两个结果。

#### 思路

用辗转相除法求最大公约数。每次算出 `a % b`，再将 `(a, b)` 更新为 `(b, 余数)`。当 `b` 为 `0` 时，`a` 即为最大公约数。最小公倍数可用 `a / gcd(a, b) * b` 求得。

#### 参考代码

```c
#include <stdio.h>

long long gcd(long long a, long long b) {
    while (b != 0) {
        long long remainder = a % b;
        a = b;
        b = remainder;
    }
    return a;
}

long long lcm(long long a, long long b) {
    return a / gcd(a, b) * b;
}

int main() {
    long long a, b;
    scanf("%lld %lld", &a, &b);

    printf("%lld %lld\n", gcd(a, b), lcm(a, b));
    return 0;
}
```

#### 点评与易错点

- 先算余数，再更新 `a` 和 `b`，否则会丢失原来的 `a`。
- 最小公倍数可能大于 `int` 的范围。用 `long long` 参与乘法，再用 `%lld` 输入和输出。

### 3. 求解 e 的 x 次方的近似值

#### 题意

读入整数 `x` 与 `n`，其中 `-20 ≤ x ≤ 20`、`0 ≤ n ≤ 50`。求从第 `0` 项到第 `n` 项的和 `1 + x/1! + x²/2! + … + xⁿ/n!`，保留六位小数。分别编写阶乘、乘方和求和函数，求和函数调用前两个函数。

#### 思路

两个连乘函数都从 `1.0` 开始。阶乘函数逐个乘上 `1` 到阶数，乘方函数重复乘以底数。求和函数先计入第 `0` 项 `1.0`，再用两个函数计算其余各项。

#### 参考代码

```c
#include <stdio.h>

double func_fac(int n) {
    double result = 1.0;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}

double func_pow(int x, int n) {
    double result = 1.0;
    for (int i = 0; i < n; i++) {
        result *= x;
    }
    return result;
}

double func_sum(int x, int n) {
    double sum = 1.0;
    for (int i = 1; i <= n; i++) {
        sum += func_pow(x, i) / func_fac(i);
    }
    return sum;
}

int main() {
    int x, n;
    scanf("%d %d", &x, &n);

    printf("%.6f\n", func_sum(x, n));
    return 0;
}
```

#### 点评与易错点

- `n = 0` 时只保留常数项，输出 `1.000000`。`n = 1` 时共两项。
- `n` 最大可到 `50`，阶乘的连乘过程就要用 `double`，否则整型中间值可能溢出。

### 4. 浮点数拆分

#### 题意

读入一个绝对值小于 `10000`、小数位数不超过六位的十进制数。先把向零截断的整数部分和带符号的小数部分分别写入两个字符数组，再分别通过函数转回整数和浮点数后输出。小数部分保留六位，值为零时输出 `0.000000`。

#### 思路

用 `(int)num` 得到整数部分，原数减去它后加上很小的 `1e-7`，得到用于后续转换的小数部分。整数部分从最高位开始取数字，每个数字加上 `'0'` 就得到对应字符。小数部分先取绝对值，再换算成整数个百万分之一，依次写入六个字符。转回数值时，用 `字符 - '0'` 恢复数字，按十进制逐位累加。

#### 参考代码

```c
#include <stdio.h>

void splitFloat(double num, char intPart[], char floatPart[]) {
    int whole = (int)num;
    double fraction = num - whole + 1e-7;
    int i = 0;

    if (whole < 0) {
        intPart[i] = '-';
        i++;
        whole = -whole;
    }

    int place = 1;
    while (whole / place >= 10) {
        place *= 10;
    }
    while (place > 0) {
        intPart[i] = '0' + whole / place % 10;
        i++;
        place /= 10;
    }
    intPart[i] = '\0';

    i = 0;
    if (fraction < 0.0) {
        floatPart[i] = '-';
        i++;
        fraction = -fraction;
    }
    floatPart[i] = '0';
    floatPart[i + 1] = '.';
    i += 2;

    int digits = (int)(fraction * 1000000.0 + 0.5);
    for (place = 100000; place > 0; place /= 10) {
        floatPart[i] = '0' + digits / place % 10;
        i++;
    }
    floatPart[i] = '\0';
}

int char2int(char s[]) {
    int i = 0, sign = 1, value = 0;
    if (s[0] == '-') {
        sign = -1;
        i = 1;
    }
    while (s[i] != '\0') {
        value = value * 10 + (s[i] - '0');
        i++;
    }
    return sign * value;
}

double char2float(char s[]) {
    int i = 2, sign = 1, value = 0;
    if (s[0] == '-') {
        sign = -1;
        i = 3;
    }
    while (s[i] != '\0') {
        value = value * 10 + (s[i] - '0');
        i++;
    }
    return sign * value / 1000000.0;
}

int main() {
    double num;
    char intPart[6], floatPart[10];
    scanf("%lf", &num);

    splitFloat(num, intPart, floatPart);
    printf("%d %.6f\n", char2int(intPart), char2float(floatPart));
    return 0;
}
```

#### 点评与易错点

- 二进制浮点数只能近似表示许多十进制小数。例如输入 `2.999999`，直接计算 `(num - whole) * 1000000.0` 可能得到约 `999998.9999999999`。如果此时直接转成 `int`，就会截断为 `999998`，最后把小数部分输出成 `0.999998`，末位少了 `1`。
- `+ 1e-7` 给差值一个很小的向上偏移，相当于第六位小数单位的十分之一。正数的小数部分会略增，负数的小数部分会稍微靠近零。程序取绝对值、放大后，还会加 `0.5` 再截断，取最接近的整数。在上面的例子里，仅用这一步舍入也能得到正确的 `999999`。
- 输入 `-0.004321` 时，整数部分是 `0`，小数部分保留负号。整数输入的差值原本为零，加上 `1e-7` 后，换算出的六位数字仍全为 `0`，所以小数部分输出 `0.000000`。
- 最长的整数部分字符串形如 `-9999`，最长的小数部分字符串形如 `-0.123456`。两个数组都要为 `\0` 留一个位置。

### 5. 删除字符

#### 题意

第一行读入长度不超过 `1000` 的字符串，第二行读入一个字符。删除所有等于该字符的位置，保留其余字符的相对顺序。原字符串可以含空格，待删除字符也可以是空格。匹配区分大小写。

#### 思路

用 `fgets` 读取整行，找到行末后写入 `\0`。删除时用两个下标，`read` 扫描原串，`write` 标记下一个保留字符应写入的位置。扫描结束后在 `write` 处补上 `\0`。

#### 参考代码

```c
#include <stdio.h>

void getString(char s[], int capacity) {
    if (fgets(s, capacity, stdin) == NULL) {
        s[0] = '\0';
        return;
    }

    int i = 0;
    while (s[i] != '\0' && s[i] != '\n' && s[i] != '\r') {
        i++;
    }
    s[i] = '\0';
}

void deleteCharInString(char s[], char target) {
    int write = 0;
    for (int read = 0; s[read] != '\0'; read++) {
        if (s[read] != target) {
            s[write] = s[read];
            write++;
        }
    }
    s[write] = '\0';
}

int main() {
    char s[1003];
    getString(s, 1003);

    int target = getchar();
    if (target == EOF) {
        return 0;
    }
    deleteCharInString(s, (char)target);
    printf("%s\n", s);
    return 0;
}
```

#### 点评与易错点

- `getchar()` 直接取得第二行的第一个字符，待删除字符为空格时也能读到。数组为正文、行尾字符和 `\0` 留足了空间。
- 删除全部字符后，`write` 仍为 `0`，此时 `s[0]` 应写入 `\0`，输出一个空行。

### 6. 字符串复制

#### 题意

读入一行长度不超过 `1000` 的字符串，再读入 `pos` 和 `len`。第一行输出完整字符串的副本，第二行输出从下标 `pos` 起、最多 `len` 个字符的副本。`pos` 为负数或超过串长、或者 `len` 为负数时，第二行输出 `Error`。

#### 思路

先计算原串长度来检查参数。参数合法时，逐个把 `s[pos + i]` 复制到 `t[i]`，达到 `len` 或读到 `\0` 时停止。完整复制可从下标 `0` 开始，指定最多复制 `1000` 个字符。

#### 参考代码

```c
#include <stdio.h>

void getString(char s[], int capacity) {
    if (fgets(s, capacity, stdin) == NULL) {
        s[0] = '\0';
        return;
    }

    int i = 0;
    while (s[i] != '\0' && s[i] != '\n' && s[i] != '\r') {
        i++;
    }
    s[i] = '\0';
}

int strCopy(char t[], char s[], int pos, int len) {
    int length = 0;
    while (s[length] != '\0') {
        length++;
    }
    if (pos < 0 || pos > length || len < 0) {
        return 0;
    }

    int i = 0;
    while (i < len && s[pos + i] != '\0') {
        t[i] = s[pos + i];
        i++;
    }
    t[i] = '\0';
    return 1;
}

int main() {
    char s[1003], t[1001];
    int pos, len;
    getString(s, 1003);
    scanf("%d %d", &pos, &len);

    strCopy(t, s, 0, 1000);
    printf("%s\n", t);
    if (strCopy(t, s, pos, len)) {
        printf("%s\n", t);
    } else {
        printf("Error\n");
    }

    return 0;
}
```

#### 点评与易错点

- `pos` 等于串长时刚好指向 `\0`，因此复制成功，结果为空串。`len` 为 `0` 时也得到空串。
- 即使 `len` 很大，碰到原串的 `\0` 也立即停止。每次复制成功后都应在目标串中写入新的 `\0`。

## 补充题：投票与字符串匹配

### 1. 模拟投票过程

#### 题意

用结构体数组保存至多 `100` 位候选人，读入各人的编号、姓名和性别，得票数从 `0` 开始。编号和姓名各自唯一。指令 `0 id` 按编号投票，`1 name` 按姓名投票，未找到候选人时忽略该票。读到 `10` 后，按输入顺序输出各人的编号、姓名、性别和票数。

#### 思路

分别用函数读入候选人、按编号投票、按姓名投票和输出结果。投票时顺序查找候选人，找到后加一票并结束本次查找。比较姓名时逐个比较字符，两个字符串都在同一位置结束才算完全相同。

#### 参考代码

```c
#include <stdio.h>

struct Candidate {
    int id;
    char name[30];
    char gender;
    unsigned votes;
};

void readCandidates(struct Candidate candidates[], int n) {
    for (int i = 0; i < n; i++) {
        scanf("%d %29s %c", &candidates[i].id,
              candidates[i].name, &candidates[i].gender);
        candidates[i].votes = 0;
    }
}

void voteById(struct Candidate candidates[], int n, int id) {
    for (int i = 0; i < n; i++) {
        if (candidates[i].id == id) {
            candidates[i].votes++;
            return;
        }
    }
}

int sameName(char a[], char b[]) {
    int i = 0;
    while (a[i] != '\0' && a[i] == b[i]) {
        i++;
    }
    return a[i] == b[i];
}

void voteByName(struct Candidate candidates[], int n, char name[]) {
    for (int i = 0; i < n; i++) {
        if (sameName(candidates[i].name, name)) {
            candidates[i].votes++;
            return;
        }
    }
}

void printResults(struct Candidate candidates[], int n) {
    for (int i = 0; i < n; i++) {
        printf("%d %s %c %u\n", candidates[i].id, candidates[i].name,
               candidates[i].gender, candidates[i].votes);
    }
}

int main() {
    struct Candidate candidates[100];
    int n, command;
    scanf("%d", &n);
    readCandidates(candidates, n);

    while (scanf("%d", &command) == 1 && command != 10) {
        if (command == 0) {
            int id;
            scanf("%d", &id);
            voteById(candidates, n, id);
        } else if (command == 1) {
            char name[30];
            scanf("%29s", name);
            voteByName(candidates, n, name);
        }
    }

    printResults(candidates, n);
    return 0;
}
```

#### 点评与易错点

- `Li` 和 `li` 不相等，`Li` 和 `Lili` 也不相等。共同前缀相同后还要检查结束位置。
- `%29s` 为姓名数组末尾的 `\0` 留出空间。读取性别的 `%c` 前有一个空格，用来跳过姓名后的分隔空白。

### 2. 字符串匹配

#### 题意

第一行是文本，第二行是非空模式串，两者长度都不超过 `1000`。若模式串是文本中连续的一段，原样输出整行文本，否则输出 `Not found`。匹配区分大小写。读取和匹配分别用函数实现，读取函数中使用 `fgets`。

#### 思路

从文本的每个位置尝试匹配。从当前位置和模式开头出发，逐个比较字符。若模式串先匹配完，就找到了。遇到不同字符或文本先结束，就继续尝试下一个起点。

#### 参考代码

```c
#include <stdio.h>

void getString(char s[], int capacity) {
    if (fgets(s, capacity, stdin) == NULL) {
        s[0] = '\0';
        return;
    }

    int i = 0;
    while (s[i] != '\0' && s[i] != '\n' && s[i] != '\r') {
        i++;
    }
    s[i] = '\0';
}

int containsPattern(char text[], char pattern[]) {
    for (int i = 0; text[i] != '\0'; i++) {
        int j = 0;
        while (pattern[j] != '\0' && text[i + j] != '\0' &&
               text[i + j] == pattern[j]) {
            j++;
        }
        if (pattern[j] == '\0') {
            return 1;
        }
    }
    return 0;
}

int main() {
    char text[1003], pattern[1003];
    getString(text, 1003);
    getString(pattern, 1003);

    if (containsPattern(text, pattern)) {
        printf("%s\n", text);
    } else {
        printf("Not found\n");
    }

    return 0;
}
```

#### 点评与易错点

- 每换一个起点就把 `j` 重置为 `0`。例如在 `aaab` 中查找 `aab`，从下标 `0` 匹配失败后，仍要尝试下标 `1`。
- 读到文本的 `\0` 后要停止这一次比较。匹配成功时输出原文本，行内和行首尾的空格都保留。
