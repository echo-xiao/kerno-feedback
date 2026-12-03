# Kerno 数据格式

Kerno 把你的笔记存在你自己的 GitHub 仓库（默认叫 `kerno-data`，私有）里。下面是仓库长什么样、每种文件怎么写。自己整理好的文件，对着这一页比一下就行。

## 仓库长这样

```
kerno-data/
  cards/
    lc-0022-generate-parentheses/
      card.md        你的笔记（自己写 / AI 转）
      meta.json      插件自动生成，不用写
  lists/
    neetcode-250.md  题单，一份一个文件
    秋招冲刺.md
```

- 文件夹名 = `lc-` + 四位题号 + LeetCode 题目链接里的那段英文（slug）。例如 `https://leetcode.com/problems/generate-parentheses/` → `lc-0022-generate-parentheses`。
- 别的目录（`activity` / `plans` / `policies` / `reviews`）插件自己管，不用碰。

## 笔记 · `cards/…/card.md`

````markdown
# 22. 括号生成

你的笔记正文……这道题的关键是<mark>**一句你想记住的话**</mark>。

```python
def generateParenthesis(n): ...
```

#回溯 #面试/字节
````

- 第一行：`# 题号. 题名`。
- 重点：`<mark>**…**</mark>`。
- 代码放进代码块并标语言。
- 最后一行写标签。标签可以分层，例如 `#公司/Meta`、`#题型/二叉树`。

## 题单 · `lists/*.md`

```markdown
# NeetCode 250

| 题号 | 题目 | 难度 |
| --- | --- | --- |
| [1929](https://leetcode.com/problems/concatenation-of-array/) | Concatenation of Array | Easy |
| [217](https://leetcode.com/problems/contains-duplicate/) | Contains Duplicate | Easy |
```

- 只要标题和一张表；行的顺序就是做题顺序。
- 做没做过、什么时候做的，插件自己算，不写在这里。

## `meta.json`

插件自动生成和更新（建立时间、更新时间、标签、复习日期），不用手写。

## prompt · 转笔记

把以前的笔记（Notion 导出等）交给你自己的 AI，转好放进仓库。Kerno 本身不调用 AI。

```
把下面的笔记整理成 Kerno 仓库里的文件。规则：
1. 一道 LeetCode 题一个文件，路径是 cards/lc-<四位题号>-<题目 slug>/card.md，
   例如 cards/lc-0022-generate-parentheses/card.md。一次给多道就分别输出多个文件，每个文件前写出路径。
2. 第一行写「# 题号. 题名」，例如「# 22. 括号生成」。
3. 正文用我的原话，不要改写、不要总结、不要补充；只去掉和这道题无关的内容。
4. 重点句子用 <mark>**…**</mark> 标出（原文里加粗、高亮、标颜色的地方）。
5. 代码放进代码块并标语言，例如 ```python，代码一个字都不要改。
6. 最后一行写标签，形如 #回溯 #动态规划 #面试/字节；标签是多道题共用的分类，不要为每道题造一个专属标签。
7. 不要写 meta.json、不要加 YAML 头、不要加「题目描述」小节、不要编造日期。

笔记：
<在这里粘贴，或者上传 Notion 导出的文件>
```

## prompt · 建题单

```
把下面的题目整理成 Kerno 能读的题单，输出一个 Markdown 文件。规则：
1. 第一行写「# 题单名」，例如「# 秋招冲刺」。
2. 下面只放一张表，不要别的说明文字、不要分小节。
3. 表头固定是「| 题号 | 题目 | 难度 |」，第二行是「| --- | --- | --- |」。
4. 每道题一行：题号写 LeetCode 题号，可以写成链接，例如 [22](https://leetcode.com/problems/generate-parentheses/)；题目写题名；难度写 Easy / Medium / Hard。
5. 行的顺序就是做题顺序；同一道题只出现一次。

题目：
<在这里粘贴题目列表，或者给一个题单链接>
```
