# Templates Reference

## DPAR Knowledge Card

每个原子知识点必须生成 DPAR 知识卡片，格式如下：

```markdown
## 知识点名称

### Definition

它是什么？给出简洁且准确的定义。

---

### Principle

为什么能够工作？解释其核心机制、运行逻辑或底层原理。

---

### Application

如何应用？

#### Applicable Scenarios

适用场景：

* 场景1
* 场景2
* 场景3

#### Best Practices

最佳实践：

* 建议1
* 建议2

#### Cautions

注意事项：

* 风险1
* 风险2

---

### Related

相关知识：

* 知识A
* 知识B
* 知识C

知识关系：

知识A → 当前知识点
当前知识点 → 知识B
```

**要求**：不得编造，如果原文未提及则不要补充。

---

## Methodology Extraction

如果发现方法论、框架、模型、流程、策略，必须提取至方法论库：

```markdown
# 方法论名称

## Core Idea

核心思想

---

## Workflow

步骤1
↓
步骤2
↓
步骤3

---

## Applicable Scenarios

适用场景

---

## Advantages

优势

---

## Limitations

局限性
```

---

## Best Practice Extraction

重点关注老师反复强调的注意、踩坑、经验、建议、实战心得，提炼为：

```markdown
# Best Practices

## 经验名称

### Scenario

适用场景

### Recommendation

建议

### Reason

原因

### Risk

风险
```

---

## Case Study Extraction

如果发现案例，采用 STAR 结构：

```markdown
# 案例名称

## Situation

背景

---

## Task

目标

---

## Action

行动

---

## Result

结果
```

---

## Full Knowledge Document Structure

```markdown
# Knowledge Document

## Knowledge Profile

### Primary Topic

### Secondary Topics

### One-line Summary

### Core Problems

### Key Takeaways

---

## Core Knowledge

### 一级知识点

#### 二级知识点

##### 原子知识点

###### DPAR Card

Definition：

Principle：

Application：

Related：

---

## Methodologies

方法论库

---

## Best Practices

经验库

---

## Case Studies

案例库

---

## Actionable Checklist

从全文提炼可执行行动清单。

要求：可落地、可操作、可验证。

---

## Further Learning

提炼后续值得深入学习的方向。
```
