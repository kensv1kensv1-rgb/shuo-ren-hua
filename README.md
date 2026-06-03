# 说人话 · shuo-ren-hua

> 一个 Claude Code / Claude Skill：把任何概念、术语、问题，**讲成谁都听得懂的大白话**——再画张图、举两个例子，最后出题考你，循环批改直到你真正学会。

A Claude Skill that explains any concept in plain, everyday language: a jargon-free explanation, a hand-drawn diagram, two real-life examples, and a quiz loop that grades your answers until you genuinely get it (95+).

---

## 这个技能会做什么

每次回答都严格按四块走：

1. **【大白话解释】** — 先打比方、再讲定义，句子短、用口语，不躲在术语后面。
2. **【画张图】** — 自己动手画一张干净的示意图，和比方对上，一图秒懂。
3. **【举两个例子】** — 两个贴近生活、互不相同的例子，把抽象落地。
4. **【考考你】** — 出题反过来考你，打分 + 点评 + 再出题，循环到 95 分以上；最后还有一道固定题：用你自己的话总结一遍。

## 什么时候会触发

只要你想「听懂」某个东西就行，比如说：

- 「说人话」「讲简单点」「通俗解释一下」「用大白话讲」「别整术语」
- 「这是啥意思」「什么是 X」「X 是什么意思」「X 怎么理解」

哪怕没明说，话题一专业、抽象、术语多，或者你表现出没听懂，它也会优先用这个技能。

## 安装

把 `shuo-ren-hua/` 目录（含 `SKILL.md`）放进你的 skills 目录即可：

```bash
git clone https://github.com/kensv1kensv1-rgb/shuo-ren-hua.git
# 然后把 SKILL.md 放到你的 Claude skills 目录下的 shuo-ren-hua/ 子目录中
```

目录结构：

```
shuo-ren-hua/
└── SKILL.md
```

## 协议

[MIT](./LICENSE)
