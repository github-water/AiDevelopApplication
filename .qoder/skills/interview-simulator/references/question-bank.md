# 面试题库 — 按技术方向分类

本文档为面试模拟器提供按方向分类的面试问题参考。SKILL.md 中的问题生成策略应优先从用户 JD 方向对应分类中选题，并结合用户简历经历进行个性化改编。

---

## 📌 多模态 / 计算机视觉 (CV)

### 基础概念

1. **CNN vs Transformer 在视觉任务中的优劣对比？什么场景下你选哪个？**
   - 追问：ViT 的 patch embedding 设计为什么有效？patch size 如何选择？

2. **讲一下注意力机制（Attention Mechanism）的演变历程。**
   - 追问：Self-Attention 的时间/空间复杂度是多少？有哪些优化方法？（Linear Attention, Flash Attention, Sparse Attention）

3. **卷积神经网络中感受野的概念？如何有效增大感受野？**

4. **Batch Normalization vs Layer Normalization vs Group Norm，各适用于什么场景？**

### 多模态对齐

5. **CLIP 的核心思想是什么？对比学习在这里是怎么工作的？**
   - 追问：CLIP 的 zero-shot 能力从哪里来？有什么局限？

6. **多模态大模型（如 LLaVA 系列）的架构设计演进？**
   - 追问：Projector（连接器）的设计选择？MLP vs Q-Former vs Resampler？

7. **视觉编码器选型：CLIP ViT vs SigLIP vs DINOv2，各自的特点？**

8. **多模态指令微调的数据构建策略？如何保证数据质量？**

### 图像/视频生成

9. **Diffusion Model 的核心原理？DDPM 的前向和反向过程？**
   - 追问：Classifier-Free Guidance 是怎么工作的？为什么有效？

10. **Diffusion vs VAE vs GAN vs Flow-based，生成模型路线对比？**
    - 追问：为什么 Diffusion 在图像生成上超越了 GAN？

11. **视频生成的挑战相比图像生成多了哪些？时序建模的方法？**（Sora/Video DiT/AnimateDiff）

12. **3D 生成方向：NeRF vs 3D Gaussian Splatting 的原理和优劣？**

### 工程与部署

13. **模型量化：INT8/INT4/FP8 的原理？精度损失如何控制？**
    - 追问：PTQ vs QAT？LLM.int8()/GPTQ/AWQ 各自思路？

14. **TensorRT 推理优化的核心手段？你实际用过哪些？**

15. **大规模数据预处理 pipeline 怎么设计？遇到过哪些坑？**

---

## 📌 自然语言处理 (NLP) / 大语言模型 (LLM)

### 基础

16. **Transformer 架构的核心组件？Positional Encoding 的几种方案及优劣？**（Sinusoidal/RoPE/ALiBi/Learned）

17. **BERT（Encoder-only）vs GPT（Decoder-only）vs T5（Encoder-Decoder），本质区别和应用场景？**

18. **Pre-training + Fine-tuning Paradigm vs Prompting/In-context Learning 的区别？**

19. **Tokenization 方法：BPE vs WordPiece vs SentencePiece vs Unigram？中文分词的特殊考量？**

### LLM 进阶

20. **RLHF（基于人类反馈的强化学习）的完整流程？RM 模型怎么训练？PPO 的作用？**
    - 追问：DPO 相比 RLHF 的优势和不足？ORPO 呢？

21. **长文本处理的方案？Sliding Window / RoPE 扩展 / Ring Attention / RAG？**

22. **RAG（检索增强生成）的完整 pipeline？检索质量怎么评估和优化？**

23. **LLM 推理优化：KV Cache / PagedAttention / Continuous Batching / Speculative Decoding？**
    - 追问：vLLM 的核心设计？Memory Manager 怎么工作？

24. **MoE（混合专家模型）的原理？Load Balancing Loss？Sparse MoE vs Dense？**

25. **Agent / Tool Use / Function Calling 的实现方式？ReAct / Plan-and-execute？**

26. **幻觉（Hallucination）问题的成因和缓解策略？**

---

## 📌 工程能力 / 系统设计

27. **分布式训练：Data Parallelism vs Tensor Parallelism vs Pipeline Parallelism vs FSDP？各解决什么问题？**

28. **训练一个大模型时的显存瓶颈怎么分析？Gradient Checkpointing / ZeRO / Mixed Precision？**

29. **模型服务化架构设计：如何支持高并发低延迟推理？负载均衡、批处理、缓存策略？**

30. **CUDA 编程基础：Thread / Block / Grid？Memory Hierarchy（Register / Shared Memory / Global Memory）？**
    - 追问：写过一个 CUDA kernel 吗？讲一下你的优化经验。

31. **CI/CD for ML：模型训练实验管理、版本控制、自动化测试怎么做？**

32. **线上模型 A/B Test 怎么设计？指标选取？统计显著性判断？**

---

## 📌 研究方法论 / 学术素养

33. **讲一篇你觉得最有影响力的论文（不限于自己的），它的核心贡献是什么？有什么局限性？**

34. **你如何跟进领域前沿？关注的会议/博主/实验室？信息过滤策略？**

35. **如果给你一个全新的研究方向，你会怎么开始？从文献调研到确定研究问题到实验验证的流程？**

36. **论文复现中的常见坑？你和原论文结果不一致时怎么排查？**

37. **好的 Research Question 应该具备什么特征？**

38. **作为第一作者发表顶会论文的经验？审稿意见怎么回复？**

---

## 📌 项目深挖模板

针对简历中每个项目，可从以下角度切入：

**理解与设计：**
- "这个项目的背景是什么？要解决什么核心问题？"
- "整体架构是怎样的？能画个简图描述吗？"
- "当时的技术选型是怎么做的？考虑了哪些备选方案？"

**执行与细节：**
- "你在项目中具体负责哪个部分？"
- "遇到的最大技术难点是什么？怎么解决的？"
- "有没有做过什么关键的 ablation study？结果怎样？"

**成果与反思：**
- "最终效果怎么样？和 baseline/SOTA 比如何？"
- "如果现在重新做这个项目，你会做哪些不同的选择？"
- "这个项目的不足之处在哪里？后续有改进计划吗？"

---

## 📌 行为 / 情景问题

39. **讲一次你在项目中和技术团队产生分歧的经历。最终怎么解决的？**

40. **你最近一次学习全新技术领域的经历是怎样的？怎么快速上手的？**

41. **描述一个你失败的项目或实验。你从中学到了什么？**

42. **如果你的研究和工程目标发生冲突（比如追求SOTA vs 落地可行性），你怎么平衡？**

43. **你更倾向于独立工作还是协作？举个例子说明。**

44. **你对我们这个方向未来3年的发展怎么看？**
