---
date: 2026-12-15
categories:
  - 作业
---

# Lab 5 书面作业参考答案

本次作业画两张程序流程图，分别对应 `else if` 判断 BMI 和例 3.27 的穷举推理。

<!-- more -->

## 1. 用 `else if` 判断 BMI

输入身高（米）和体重（千克），用体重除以身高的平方得到 BMI。输出 BMI 时保留两位小数，分支判断用计算得到的 `bmi` 值。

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

沿每个判断框的「否」分支往下走时，上一档的上界就是下一档的下界。例如第一个条件为假时，已经知道 `bmi ≥ 18.5`，第二个框只需检查 `bmi < 24.9`。

## 2. 例 3.27　用穷举法解决简单推理问题

依次假设 A、B、C、D 做了好事，用 `theone` 表示当前假设的人。四人的话依次对应 `theone != 'A'`、`theone == 'C'`、`theone == 'D'`、`theone != 'D'`。D 所说的「他」指 C。关系表达式为真时值是 `1`，为假时是 `0`，所以相加就得到说真话的人数 `sum`。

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

找到满足条件的人后，用 `break` 离开循环，随后检查 `flag`。逐个代入可得下表。

| 假设做好事的人 | A 的话 | B 的话 | C 的话 | D 的话 | 真话数 |
| --- | --- | --- | --- | --- | --- |
| A | 假 | 假 | 假 | 真 | 1 |
| B | 真 | 假 | 假 | 真 | 2 |
| C | 真 | 真 | 假 | 真 | 3 |
| D | 真 | 假 | 真 | 假 | 2 |

只有假设 **C** 做了好事时，恰好有三句话为真，所以做好事的人是 **C**。
