# 注意力机制（Attention）由浅入深

一门重视**直觉、可视化和动手写代码**的注意力机制课程。讲解用中文，术语保留英文，代码在 Google Colab 中运行。

**目标**：理解大模型原理、能应对面试问题、为做研究打基础。

## 每课的固定结构

每一课包含一个 Colab notebook 和一个可交互网页：

> 直觉与类比 → 手算小例子 → 可视化 → NumPy 实现 → PyTorch 实现 → 面试角 → 练习（答案折叠）

## 怎么打开

- **Colab**：打开 notebook 顶部的 "Open in Colab" 按钮。也可以在 Colab 中选「文件 → 打开笔记本 → GitHub」，搜索本仓库，并把分支切到 `Learn-Attention`。
- **交互页**：notebook 开头有链接。`viz/` 目录里的 HTML 文件也可以直接用浏览器打开。

## 大纲

| # | 主题 | 重点直觉 / 实验 | 状态 |
|---|---|---|---|
| 0 | [三块积木：点积、softmax、加权平均](lessons/L00_building_blocks.ipynb) | 点积 = 相似度；softmax 把"差多少"变成"差几倍"；加权平均 = 调色；PyTorch 速成 | ✅ |
| 1 | [注意力 = 软查字典](lessons/L01_qkv_soft_lookup.ipynb) | 硬查找 vs 软查找；为什么拆成 Query / Key / Value；手算一个句子的自注意力；训练单层注意力做联想回忆，读出 QK / OV 电路 | ✅ |
| 2 | [缩放点积：为什么除以 √d](lessons/L02_scaling_sqrt_dk.ipynb) | 点积方差随维度增长；softmax 饱和；梯度消失 | ✅ |
| 3 | [自注意力的完整一层：it 指向谁](lessons/L03_full_attention_layer.ipynb) | 手写两层注意力解决 "it" 指代；输出投影 W_O 决定写进哪个格子；残差连接与 residual stream；消融实验（Q/K/V 的基础已在第 1 课讲过） | ✅ |
| 4 | Mask | padding mask；因果 mask（GPT 为什么不能偷看后面的词） | |
| 5 | 多头注意力（Multi-Head） | 不同的头学到不同的关系；按头可视化 | |
| 6 | 位置编码 | 置换不变性实验；sin/cos 编码；RoPE | |
| 7 | 拼出 Transformer 并训练 | 用复制或排序任务，看注意力模式怎么一步步学出来 | |
| 8 | 交叉注意力（Cross-Attention） | 翻译里的词对齐 | |
| 9 | 效率 | O(n²)；KV Cache；MQA/GQA；FlashAttention 的思路 | |
| 10 | 观察真实模型 | 抽出 GPT-2 的注意力；在真实句子上看 "it" 指向谁；induction head | |

## 目录

```
lessons/   每课一个 notebook（已执行，带输出）
viz/       每课的交互网页（单文件 HTML）
```
