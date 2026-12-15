---
date: 2026-12-15
categories:
  - 作业
---

# Lab 5 书面作业参考答案

本次作业画两张程序流程图，分别对应 `else if` 判断 BMI 和例 3.27 的穷举推理。下面附上作业附件里的原程序和逐题解析。

<!-- more -->

## 1. 用 `else if` 判断 BMI

### 原程序

```c
#include<stdio.h>
int main() {
    float height,bmi;
    int weight;
    printf("输入身高（米):");scanf("%f",&height);
    printf("输入体重（千克):");scanf("%d",&weight);
    bmi = weight / (height * height);
    printf("BMI指数为：%.2f\n",bmi);
    if(bmi < 18.5)               //else-if形式构成多路选择
        printf("体重过轻");
    else if(bmi >= 18.5 && bmi < 24.9)
        printf("正常范围，注意保持");
    else if(bmi >= 24.9 && bmi < 29.9)
        printf("体重偏重");
    else
        printf("太重了！");
    return 0;
}
```

### 程序解析

1. `height` 用 `float` 保存，以米为单位，用 `%f` 读入。`weight` 用 `int` 保存，以千克为单位，用 `%d` 读入。算 `weight / (height * height)` 时，分母是浮点数，除法会保留小数部分。
2. `%.2f` 把 BMI 显示到小数点后两位。比如输入身高 `1.75`、体重 `70`，计算结果约为 `22.85714`，显示为 `22.86`。后续比较用变量 `bmi` 里保存的值。
3. `if ... else if ... else` 按顺序检查条件。某个条件成立后，程序输出对应提示并跳过这个结构里的其余分支。以 `22.85714` 为例，第一个条件为假，第二个条件为真，输出「正常范围，注意保持」。

### 流程图

沿每个判断框的「否」分支往下走时，上一档的上界就是下一档的下界。例如第一个条件为假时，已经知道 `bmi ≥ 18.5`，第二个框只需检查 `bmi < 24.9`。

```mermaid
flowchart TD
    Start([开始]) --> Input[/"输入身高 height 和体重 weight"/]
    Input --> Calc["bmi ← weight / (height × height)"]
    Calc --> Print[/"输出 BMI，保留两位小数"/]
    Print --> Low{"bmi < 18.5？"}
    Low -->|是| Under[/"输出 体重过轻"/]
    Low -->|否| Normal{"bmi < 24.9？"}
    Normal -->|是| InRange[/"输出 正常范围，注意保持"/]
    Normal -->|否| High{"bmi < 29.9？"}
    High -->|是| Over[/"输出 体重偏重"/]
    High -->|否| Top[/"输出 太重了！"/]
    Under --> Finish([结束])
    InRange --> Finish
    Over --> Finish
    Top --> Finish
```

## 2. 例 3.27　用穷举法解决简单推理问题

### 原程序

附件在 `return 0;` 后缺少结束 `main` 的右花括号，下面已补上。

```c
#include<stdio.h>
#include<stdio.h>
int main() {
    int k, flag = 0, sum = 0;
    char theone;
    for(k = 0; k < 4; k = k + 1) {
        theone = 'A' +k;
        sum = (theone != 'A') + (theone == 'C')
            + (theone == 'D') + (theone != 'D');
        if(sum == 3) {
            flag = 1;
            printf("This man is %c\n",theone);
            break;
        }
    }
    if(flag == 0)
        printf("No found!\n");
    return 0;
}
```

### 程序解析

**先选一个人做假设，再用同一个假设判断四句话。** `for` 循环从 `k = 0` 开始，每轮用 `theone = 'A' + k` 得到当前候选人。这样 `0`、`1`、`2`、`3` 分别对应 `'A'`、`'B'`、`'C'`、`'D'`。例如 `k = 2` 时，`theone` 是 `'C'`，这一轮的四个表达式都用 `'C'` 来计算。

| 谁说的 | 这句话什么时候为真 | C 表达式 |
| --- | --- | --- |
| A | 做好事的人不是 A | `theone != 'A'` |
| B | 做好事的人是 C | `theone == 'C'` |
| C | 做好事的人是 D | `theone == 'D'` |
| D | C 的话为假，也就是做好事的人不是 D | `theone != 'D'` |

D 说「他胡说」是在否定 C 的话。C 说的是「做好事的人是 D」，所以 D 的话对应 `theone != 'D'`。C 和 D 的两个条件恰好一真一假。

在 C 语言中，比较式为真得到 `1`，为假得到 `0`。原程序把四个比较结果相加，再用 `sum = ...` 保存这一轮的真话数。每换一个假设，`sum` 都会被重新计算。

| 假设做好事的人 | A 的话 | B 的话 | C 的话 | D 的话 | 真话数 |
| --- | --- | --- | --- | --- | --- |
| A | 假 | 假 | 假 | 真 | 1 |
| B | 真 | 假 | 假 | 真 | 2 |
| C | 真 | 真 | 假 | 真 | 3 |
| D | 真 | 假 | 真 | 假 | 2 |

程序先试 A 和 B，两轮分别得到 `1` 和 `2`，所以继续循环。试到 C 时，四个比较结果依次是 `1`、`1`、`0`、`1`，满足 `sum == 3`。于是程序把 `flag` 设为 `1`，输出 `This man is C`，然后用 `break` 跳出循环。表中的 D 是为了核对唯一解而补列的，原程序找到 C 后就停止枚举。

`flag` 保存「有没有找到答案」。循环结束后还会执行 `if(flag == 0)`，只有所有假设都试完且始终没找到答案时，才打印 `No found!`。

### 流程图

```mermaid
flowchart TD
    Start([开始]) --> Init["k ← 0，flag ← 0"]
    Init --> More{"k < 4？"}
    More -->|是| Pick["theone ← 'A' + k"]
    Pick --> Count["计算四个关系表达式的和 sum"]
    Count --> Fits{"sum == 3？"}
    Fits -->|否| Next["k ← k + 1"]
    Next --> More
    Fits -->|是| Found["flag ← 1"]
    Found --> Print[/"输出做好事者 theone"/]
    Print --> Check{"flag == 0？"}
    More -->|否| Check
    Check -->|是| NotFound[/"输出 No found!"/]
    Check -->|否| Finish([结束])
    NotFound --> Finish
```
