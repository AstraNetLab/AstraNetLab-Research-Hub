# LMCache: An Efficient KV Cache Layer for Enterprise-Scale LLM Inference

- **作者**：Yuhan Liu、Jiayi Yao、Yihua Cheng、Yuwei An、Xiaokun Chen、Shaoting Feng、Yuyang Huang、Samuel Shen、Rui Zhang、Kuntai Du、Junchen Jiang
- **单位**：Tensormesh Inc.、University of Chicago
- **发表信息**：arXiv预印本，2025年。正式发表信息待核实。
- **原文**：[arXiv:2510.09665v2](https://arxiv.org/abs/2510.09665v2)
- **代码**：[LMCache](https://github.com/LMCache/LMCache)
- **研究方向**：KVCache与大模型推理
- **阅读范围**：论文全文，arXiv v2，2025年12月5日
- **文献贡献者**：heyao
- **整理方式**：AI辅助整理，尚待人工复核

## 快速了解

- **研究问题**：如何在推理引擎与GPU、CPU、存储和网络之间高效管理和搬运KVCache，支持跨请求复用以及Prefill和Decode分离。
- **核心思路**：在推理引擎与存储和网络设备之间引入KVCache层，以连接器对接推理引擎，并提供缓存存取、查询和管理接口。
- **关键机制**：按chunk批量传输、逐层流水线与异步预取、减少数据副本、分层存储，以及面向路由和调度的缓存控制接口。
- **主要结果**：论文Fig. 8中，在多轮问答和文档分析实验下，低QPS时TTFT降至基线的约1/1.9～1/8.1；相同TTFT下吞吐量达到最强基线的2.3～14倍。摘要给出跨工作负载最高15倍吞吐量，该数字并非所有实验均达到。

## 研究背景与问题

长上下文、多轮对话和文档分析等业务可能重复处理相同前缀。仅在单次请求或单个GPU上保留KVCache，难以充分利用跨请求和跨实例的复用机会。PD分离也需要将Prefill阶段产生的KVCache传递到Decode侧。GPU显存有限，系统需要在CPU内存、存储和网络之间搬运缓存，并让引擎能有效使用这些数据。参见§1、§2。

论文关注三个实现难点：小粒度KVCache搬运难以充分利用带宽；数据传输容易与推理计算相互干扰；跨设备传输会产生额外数据副本和内存开销。另一个工程问题是推理引擎接口和内部缓存布局持续变化。参见§3、§5、§6。

## 系统架构和流程

LMCache位于推理引擎与异构存储、网络设备之间。论文Fig. 6给出了KV Connector、Token Processor、Cache Engine、Event Manager、Storage Manager与Cache Controller等组件。

- **写入**：Connector准备token及GPU页地址等元数据，Token Processor确定需要保存的部分，Storage Manager经传输通道将KVCache写入后端。
- **读取**：Connector准备元数据，Token Processor识别前缀匹配的token，再经缓存查询和存储管理器取得数据，GPU Connector负责装回GPU。
- **查询**：上层路由器可向Cache Controller查询token对应缓存是否存在，LMCache worker在存储或淘汰时更新相关状态。参见§4及Fig. 6。该描述反映论文所述设计，具体行为应以实际软件版本为准。

## 关键机制

1. **批量与chunk传输**：将推理引擎的较小page聚合成可配置的chunk，使用GPU中间缓冲区和CUDA kernel完成布局转换，再批量搬运。论文给出的默认值为每chunk 256个token，具体可配置。参见§5.1。
2. **计算与I/O重叠**：逐层流水线使用不同CUDA stream安排计算与数据搬运，当前层执行时异步准备后续层缓存。系统还可利用请求排队时间预取。参见§5.2。
3. **减少冗余副本**：论文描述通过引用计数共享数据、减少多目的地传输中的复制，并使用动态卸载控制GPU与CPU之间的缓存副本。参见§5.3和Fig. 7。
4. **引擎连接器**：通过调度、元数据、加载与存储等接口对接推理引擎，降低KVCache管理与引擎内部实现的耦合。论文以vLLM接口为例列出函数。参见§6及Table 2。
5. **控制接口**：暴露缓存查找、固定、清理、搬运和压缩等能力，为上层组件管理KVCache提供接口。参见§7。

## 实验与结果

- **场景与对比**：论文评估本地前缀缓存、分布式前缀复用和PD分离，并与vLLM内置机制及部分商业服务等对比。具体硬件、模型、请求长度和负载随实验变化，应逐图核对§8。
- **Fig. 8**：在多轮问答与文档分析实验中，低QPS下TTFT为所列基线的约1/1.9～1/8.1；相同TTFT下吞吐量为最强基线的2.3～14倍。论文指出某些长上下文实验中基本vLLM CPU offloading无法运行，比较时需注意。
- **Fig. 11**：在论文的真实轨迹驱动实验中，远端后端卸载在相同TTFT下达到基本vLLM的约1.3～3倍吞吐量，具体依场景而定。
- **PD分离**：论文Fig. 12比较了LMCache与vLLM原生方案的尾时延；结果受请求负载和部署条件影响。

## 局限与阅读提示

- 论文是系统实现与评估，性能取决于模型、硬件、传输链路、工作负载和命中情况，不宜将峰值结果推广为普遍效果。
- 版本说明：本笔记基于2025年arXiv v2，软件接口和支持范围可能随项目演进。复现时需固定代码版本。
- **整理者分析**：论文提供缓存管理与搬运基础能力，针对具体部署仍需根据工作负载评估缓存放置、调度及网络成本。这是阅读思考，不是对现有研究空白的断言。

[返回KVCache方向](../../directions/kvcache-inference/README.md)
