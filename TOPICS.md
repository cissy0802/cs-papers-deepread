# 论文清单 Papers Reading List（按重要性 + 主题聚类）

BigCat 人工维护的 IT / 计算机 / AI 里程碑论文清单。**按重要性排列、并把高度相关的论文聚在一起**（如 Google 分布式系统三件套、Lamport 共识系、计算理论基石各自成簇），方便一个主题连着读透。

> **选题 / 编号规则**
> - **跨类别轮询（硬规则，别再盯着一个类别写）**：每次在「本类别下还有 slug 未做」的类别里，挑**已发布篇数最少**的那个类别（并列时按本文件从上到下的类别 `##` 顺序取靠前者）；再在该类别内挑**最靠上**的未做 slug。目的是让连续几篇雨露均沾、来自不同类别——尤其别把「深度学习 / 现代 AI」一路写下去（它已铺得很厚）。
>   - 判定：`ls *-paper*.html`（去掉 `.en` 去重）得已发布 slug 集；某 slug 属于哪个类别，看它在本文件哪个 `##` 标题下。两个「深度学习 / 现代 AI」子簇各自算一个类别（AI 已很多，「最少」规则会让它短期内自然不被选中）。
> - 文件名 `paper{N}` 的 **N 用写作顺序的下一个编号**（现有最大 N + 1），**与类别 / 清单顺序解耦**——轮询顺序不影响文件编号。
> - 这份清单**人工策划、routine 只读不改**（`publish.sh` 硬卡 TOPICS.md 改动）。全部类别都做完 → PushNotification 请 BigCat 续单、本次不发布。
> - 要加论文：插到最贴切的主题簇里，别只往末尾堆——保持「相关的在一起」。

## 深度学习 / 现代 AI
- **Transformer** — Attention Is All You Need · Vaswani 等 (Google) · 2017 — 用纯注意力取代 RNN/CNN，当代大模型的地基（**已作为样例 paper1**，slug: `attention-is-all-you-need`）
- **AlexNet** — ImageNet Classification with Deep CNNs · Krizhevsky, Sutskever, Hinton · 2012 — 点燃深度学习革命的那一篇（slug: `alexnet`）
- **ResNet** — Deep Residual Learning for Image Recognition · He 等 (MSRA) · 2015 — 残差连接让网络能训到上百层，现代深网基本构件（slug: `deep-residual-learning`）
- **ViT** — An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale · Dosovitskiy 等 (Google) · 2020 — 把图切成 patch 喂 Transformer，视觉从 CNN 换代到注意力（slug: `vision-transformer`）
- **CLIP** — Learning Transferable Visual Models From Natural Language Supervision · Radford 等 (OpenAI) · 2021 — 图文对比预训练打通视觉与语言，zero-shot 分类与多模态大模型的地基（slug: `clip`）
- **Word2Vec** — Efficient Estimation of Word Representations · Mikolov 等 (Google) · 2013 — 把词变成向量、语义可做算术，表示学习启蒙（slug: `word2vec`）
- **LSTM** — Long Short-Term Memory · Hochreiter & Schmidhuber · 1997 — 门控机制解梯度消失，Transformer 之前统治序列建模二十年的那个答案（slug: `lstm`）
- **Seq2Seq** — Sequence to Sequence Learning with Neural Networks · Sutskever 等 (Google) · 2014 — encoder-decoder 端到端学序列映射，机器翻译范式转折（slug: `seq2seq`）
- **Bahdanau Attention** — Neural Machine Translation by Jointly Learning to Align and Translate · Bahdanau 等 · 2014 — 注意力机制的起点，三年后长成 Transformer（slug: `bahdanau-attention`）
- **BERT** — Pre-training of Deep Bidirectional Transformers · Devlin 等 (Google) · 2018 — 双向预训练 + 微调范式，NLP 分水岭（slug: `bert`）
- **GPT-3** — Language Models are Few-Shot Learners · Brown 等 (OpenAI) · 2020 — 规模化 + in-context learning，通向对话大模型（slug: `gpt-3`）
- **Scaling Laws** — Scaling Laws for Neural Language Models · Kaplan 等 (OpenAI) · 2020 — 损失随规模幂律下降，"大就是好"的定量依据；与 Chinchilla (Hoffmann 等 · 2022) 的数据-参数最优配比修正对读（slug: `scaling-laws`）
- **Emergent Abilities** — Emergent Abilities of Large Language Models · Wei 等 (Google) · 2022 — 能力随规模"涌现"的观察与争议（与 Stanford "mirage" 反方对读），理解大模型评估的关键辩论（slug: `emergent-abilities`）
- **InstructGPT (RLHF)** — Training Language Models to Follow Instructions with Human Feedback · Ouyang 等 (OpenAI) · 2022 — SFT + 奖励模型 + PPO 三步，把补全模型变成对话助手的那篇（slug: `instructgpt-rlhf`）
- **Constitutional AI** — Constitutional AI: Harmlessness from AI Feedback · Bai 等 (Anthropic) · 2022 — 用一部「宪法」让 AI 自我批评替代人工无害标注（RLAIF），对齐的另一条路线（slug: `constitutional-ai`）
- **DPO** — Direct Preference Optimization: Your Language Model is Secretly a Reward Model · Rafailov, Sharma, Mitchell 等 (Stanford) · NeurIPS 2023 — 一条闭式推导证明语言模型本身隐含奖励函数，绕开独立奖励模型与 PPO 震荡；与 InstructGPT、Constitutional AI 组成对齐三部曲（arXiv:2305.18290，slug: `direct-preference-optimization`）
- **DeepSeek-R1** — DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning · DeepSeek-AI · 2025 — 开源界首次完整公开纯可验证强化学习（RLVR + GRPO）诱发长思维链自我反思与回溯的配方，标志大模型扩展轴从预训练走向后训练与测试时计算；**可配 Scaling LLM Test-Time Compute Optimally（Snell 等 · 2024，arXiv:2408.03314）对读**（arXiv:2501.12948，slug: `deepseek-r1`）
- **GAN** — Generative Adversarial Networks · Goodfellow 等 · 2014 — 两个网络对抗博弈来生成，生成式建模一大范式（slug: `generative-adversarial-networks`）

## Google 分布式系统（老三件套 · 新三驾马车 · 演进）
- **GFS** — The Google File System · Ghemawat 等 · 2003 — 廉价机器 + 副本容错撑起 PB 级分布式存储（老三件套之一，slug: `google-file-system`）
- **MapReduce** — Simplified Data Processing on Large Clusters · Dean & Ghemawat · 2004 — 把大规模并行抽象成 map+reduce，开启大数据时代（老三件套之一，slug: `map-reduce`）
- **Bigtable** — A Distributed Storage System for Structured Data · Chang 等 · 2006 — 稀疏多维有序宽表，列式存储先驱（老三件套之一，slug: `bigtable`）
- **Chubby** — The Chubby Lock Service for Loosely-Coupled Distributed Systems · Burrows · 2006 — 把 Paxos 落地成分布式锁与协调服务，GFS / Bigtable 都靠它选主与元数据一致（slug: `chubby`）
- **Percolator (Caffeine)** — Large-scale Incremental Processing Using Distributed Transactions and Notifications · Peng & Dabek · 2010 — 给 Bigtable 加跨行事务 + 通知，把批量重建索引变成增量更新，支撑 Caffeine 实时收录（新三驾马车之一，slug: `percolator`）
- **Pregel** — A System for Large-Scale Graph Processing · Malewicz 等 · 2010 — 「像顶点一样思考」的 BSP 图计算模型，PageRank 类大规模图算法的分布式框架（新三驾马车之一，slug: `pregel`）
- **Dremel** — Interactive Analysis of Web-Scale Datasets · Melnik 等 · 2010 — 列式存储 + 多级执行树，秒级交互式查询万亿行，BigQuery 的底子（新三驾马车之一，slug: `dremel`）
- **Spanner** — Google's Globally-Distributed Database · Corbett 等 · 2012 — 用 TrueTime 实现全球尺度的外部一致性事务（slug: `spanner`）
- **F1** — F1: A Distributed SQL Database That Scales · Shute 等 · 2013 — 建在 Spanner 之上的分布式 SQL 层，兼顾强一致与 SQL 生态（slug: `f1-distributed-sql`）
- **Dapper** — Large-Scale Distributed Systems Tracing · Sigelman 等 · 2010 — 分布式追踪，现代可观测性蓝本（slug: `dapper`）
- **The Tail at Scale** — Dean & Barroso · 2013 — 大规模系统里尾延迟为何致命、怎么治（slug: `tail-at-scale`）

## 深度学习 · 现代 AI（次优先 · 训练技巧 / 生成 / 强化学习）
> AI 主线（上面第一簇）已铺得比较厚，这批组件类 / RL 论文降为次优先，等分布式几簇推进后再回来做。
- **Diffusion (DDPM)** — Denoising Diffusion Probabilistic Models · Ho 等 · 2020 — 扩散模型，当代图像/视频生成主力（slug: `ddpm`）
- **Batch Normalization** — Ioffe & Szegedy (Google) · 2015 — 归一化中间激活，让深网训练更快更稳（slug: `batch-normalization`）
- **Dropout** — Srivastava 等 · 2014 — 随机「关掉」神经元来正则化（slug: `dropout`）
- **Adam** — A Method for Stochastic Optimization · Kingma & Ba · 2014 — 默认优化器，几乎每个深度模型都在用（slug: `adam-optimizer`）
- **DQN** — Playing Atari with Deep Reinforcement Learning · Mnih 等 (DeepMind) · 2013 — 深度网络从像素学会玩游戏，深度强化学习开篇（slug: `dqn-atari`）
- **AlphaGo** — Mastering the Game of Go · Silver 等 (DeepMind) · 2016 — 深度网络 + 蒙特卡洛树搜索击败围棋冠军（slug: `alphago`）

## 分布式共识 · 一致性 · 存储
- **逻辑时钟** — Time, Clocks, and the Ordering of Events · Lamport · 1978 — 逻辑时钟与 happens-before，分布式一致性思想原点（slug: `time-clocks-ordering`）
- **分布式快照** — Distributed Snapshots: Determining Global States of Distributed Systems · Chandy & Lamport · 1985 — 没有全局时钟，怎么给整个系统「拍一张一致的照」；Flink / Spark checkpoint 的直接祖宗（slug: `chandy-lamport-snapshots`）
- **拜占庭将军** — The Byzantine Generals Problem · Lamport, Shostak, Pease · 1982 — 有节点会说谎时如何达成一致（slug: `byzantine-generals`）
- **PBFT** — Practical Byzantine Fault Tolerance · Castro & Liskov (MIT) · OSDI 1999 — 首个能在异步网络上实用落地的状态机拜占庭容错算法，三阶段协议容忍少于 1/3 恶意节点，填补 1982《拜占庭将军》与 2008《Bitcoin》之间的工程缺环（slug: `pbft`）
- **FLP 不可能性** — Impossibility of Distributed Consensus with One Faulty Process · Fischer, Lynch, Paterson · 1985 — 异步网络里只要一个进程可能崩溃，就不存在确定性的共识算法；共识领域的天花板，Paxos / Raft 都在绕它（slug: `flp-impossibility`）
- **Paxos** — Paxos Made Simple · Lamport · 2001 — 分布式共识的奠基算法（的简化讲法）（slug: `paxos-made-simple`）
- **Raft** — In Search of an Understandable Consensus Algorithm · Ongaro & Ousterhout · 2014 — 为「可理解」而设计的共识算法，工业界事实标准（slug: `raft`）
- **一致性哈希** — Consistent Hashing and Random Trees · Karger 等 (MIT) · 1997 — 加减节点只搬动 1/N 的数据，Dynamo 与 Chord 共同的前置零件（slug: `consistent-hashing`）
- **Dynamo** — Amazon's Highly Available Key-value Store · DeCandia 等 · 2007 — 最终一致 + 一致性哈希 + 向量时钟，NoSQL 浪潮源头（slug: `dynamo`）
- **CAP 雏形** — Harvest, Yield, and Scalable Tolerant Systems · Fox & Brewer · 1999 — CAP 定理思想雏形，一致性与可用性取舍（slug: `harvest-yield`）
- **Chord** — A Scalable Peer-to-peer Lookup Service · Stoica 等 (MIT) · 2001 — 分布式哈希表（DHT），P2P 查找经典（slug: `chord`）
- **Kafka** — a Distributed Messaging System for Log Processing · Kreps 等 (LinkedIn) · 2011 — 以日志为中心的流处理与消息系统（slug: `kafka`）

## 数据库 · 数据模型
- **关系模型** — A Relational Model of Data for Large Shared Data Banks · E. F. Codd · 1970 — 几乎所有现代数据库的理论根（slug: `relational-model`）
- **ARIES** — A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging · Mohan 等 (IBM) · 1992 — 预写日志 + 「先重演历史再回滚」+ 补偿日志，几乎所有关系库崩溃恢复的实现蓝本；与 Codd 的「理论根」配成理论+落地一对（slug: `aries-recovery`）
- **LSM-Tree** — The Log-Structured Merge-Tree (LSM-Tree) · O'Neil, Cheng, Gawlick, O'Neil · Acta Informatica 1996 — 把随机写转化为内存缓冲 + 磁盘顺序追加与后台归并压缩，Bigtable、Cassandra、RocksDB、LevelDB 共同的写优化存储引擎祖宗（slug: `lsm-tree`）
- **SQL 隔离级别批判** — A Critique of ANSI SQL Isolation Levels · Berenson, Bernstein, Gray 等 · 1995 — 拆穿标准用「三种异常」定义隔离级别既模糊又不完备，补上真实异常与快照隔离，工程师最常踩坑的那块（slug: `ansi-sql-isolation-critique`）
- **C-Store** — A Column-oriented DBMS · Stonebraker 等 · 2005 — 按列而非按行存储 + 高压缩 + 读优化，分析型数据库换代的起点，与 Dremel 对读（slug: `c-store`）
- **Spark RDD** — Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing · Zaharia 等 (Berkeley) · 2012 — 用「血统」而非复制来容错的不可变内存数据集，MapReduce 之后大数据的主力抽象（slug: `spark-rdd`）

## 操作系统 · 网络架构
- **UNIX** — The UNIX Time-Sharing System · Ritchie & Thompson · 1974 — 定义现代操作系统哲学：一切皆文件、小工具组合（slug: `unix-time-sharing`）
- **TCP/IP 原始论文** — A Protocol for Packet Network Intercommunication · Cerf & Kahn · 1974 — 网关 + 统一数据报格式，把互不相通的异构网络拼成「网络的网络」，TCP/IP 的源头（slug: `packet-network-intercommunication`）
- **端到端原则** — End-to-End Arguments in System Design · Saltzer, Reed, Clark · 1984 — 「功能该放在哪一层」，互联网架构第一性原理（slug: `end-to-end-arguments`）
- **TCP 拥塞控制** — Congestion Avoidance and Control · Van Jacobson · 1988 — 让互联网没有在流量下崩溃（slug: `congestion-avoidance-and-control`）

## 密码学 · 安全 · 去中心化
- **公钥密码学** — New Directions in Cryptography · Diffie & Hellman · 1976 — 公钥密码学诞生，无需预共享密钥也能安全通信（slug: `new-directions-in-cryptography`）
- **RSA** — A Method for Obtaining Digital Signatures and Public-Key Cryptosystems · Rivest, Shamir, Adleman · 1978 — 第一个实用公钥体制（slug: `rsa`）
- **零知识证明** — The Knowledge Complexity of Interactive Proof-Systems · Goldwasser, Micali, Rackoff · STOC 1985 / SIAM J. Comput. 1989 — 密码学史上与公钥并列的第二大思想跃迁：「如何向对方证明我知道秘密，却不泄露关于秘密的一丝信息」（slug: `zero-knowledge-proofs`）
- **Bitcoin** — A Peer-to-Peer Electronic Cash System · Satoshi Nakamoto · 2008 — 工作量证明解决无信任双花，区块链源头（slug: `bitcoin`）
- **安全设计八原则** — The Protection of Information in Computer Systems · Saltzer & Schroeder · 1975 — 最小权限、失败即拒、机制经济性……至今仍是每本安全书第一章（slug: `protection-of-information`）
- **信任的信任** — Reflections on Trusting Trust · Ken Thompson · 1984 — 「你能信任你没亲手写的代码吗」，最深刻的安全思想实验（slug: `reflections-on-trusting-trust`）
- **Spectre** — Spectre Attacks: Exploiting Speculative Execution · Kocher, Horn 等 · IEEE S&P 2019 — 利用 CPU 推测执行与缓存侧信道跨边界窃密，打破软件抽象与硬件微架构的隔离契约；与 Ken Thompson《信任的信任》形成跨时代呼应（slug: `spectre-attacks`）

## 万维网 · 搜索 · 信息
- **超文本先知** — As We May Think · Vannevar Bush · 1945 — 预言了超链接与个人信息机器（slug: `as-we-may-think`）
- **PageRank** — The Anatomy of a Large-Scale Hypertextual Web Search Engine · Brin & Page · 1998 — PageRank，谷歌的起点（slug: `anatomy-of-a-search-engine`）

## 计算与信息理论基石
- **信息论** — A Mathematical Theory of Communication · Claude Shannon · 1948 — 信息论奠基，定义了「比特」与信道容量（slug: `mathematical-theory-of-communication`）
- **图灵机** — On Computable Numbers, with an Application to the Entscheidungsproblem · Alan Turing · 1936 — 图灵机与「可计算性」，计算理论的根（slug: `on-computable-numbers`）
- **图灵测试** — Computing Machinery and Intelligence · Alan Turing · 1950 — 「机器能思考吗」与图灵测试，AI 哲学起点（slug: `computing-machinery-and-intelligence`）
- **NP 完全性** — The Complexity of Theorem-Proving Procedures · Stephen Cook · 1971 — NP 完全性，P vs NP 问题开端（slug: `complexity-of-theorem-proving`）

## 软件工程 · 编程思想
- **结构化编程** — Go To Statement Considered Harmful · Edsger Dijkstra · 1968 — 结构化编程宣言，一封信改变编程范式（slug: `goto-considered-harmful`）
- **信息隐藏** — On the Criteria To Be Used in Decomposing Systems into Modules · David Parnas · 1972 — 模块化与封装的思想源（slug: `decomposing-systems-into-modules`）
- **没有银弹** — No Silver Bullet: Essence and Accident in Software Engineering · Fred Brooks · 1986 — 为什么软件复杂性没有银弹（slug: `no-silver-bullet`）
- **CSP** — Communicating Sequential Processes · C. A. R. Hoare · 1978 — 并发不靠共享内存、靠进程间同步通信，Go 的 channel 与 Erlang 消息传递的思想源（slug: `communicating-sequential-processes`）
- **系统设计箴言** — Hints for Computer System Design · Butler Lampson · 1983 — 「怎么做对、怎么做快、怎么做可靠」，一位系统大师把数十年经验压成一页箴言（slug: `hints-for-computer-system-design`）

## 云原生 · Serverless · 可观测性
> DDIA（2017）之后才成型的一簇：集群调度 / 函数计算 / 追踪。这批更接近工业生产报告，精读时重点提「被什么约束逼出了什么设计」，别照抄产品细节。
- **Borg** — Large-scale Cluster Management at Google with Borg · Verma 等 · 2015 — 把整个数据中心当一台机器来分配，Kubernetes 的直接前身、本簇的地基；**配 Borg, Omega, and Kubernetes（Burns 等 · 2016）对读**，前者给设计、后者给十年教训（slug: `borg`）
- **Autopilot** — Workload Autoscaling at Google · Rzadca 等 · EuroSys 2020 — 自动调每个容器 CPU/内存配额的「纵向」伸缩；它真正揭穿的是：云上的浪费主要不来自伸缩不及时，而来自工程师不会填 resource request（slug: `autopilot-autoscaling`）
- **Serverless 正反两面** — Cloud Programming Simplified: A Berkeley View on Serverless Computing · Jonas 等 (UC Berkeley) · 2019 — 该领域的标准入口，价值在于把结构性缺陷列成清单；**必须配同年反方 Serverless Computing: One Step Forward, Two Steps Back（Hellerstein 等 · CIDR 2019）对读**——同校、作者部分重合、结论相反：FaaS 强制「把数据运到代码」，逆转了分布式数据系统四十年的经验（slug: `berkeley-view-serverless`）
- **Firecracker** — Lightweight Virtualization for Serverless Applications · Agache 等 (Amazon) · NSDI 2020 — Lambda / Fargate 底下真正跑的 microVM：同时要虚拟机的隔离强度与容器的启动速度，与 Dynamo 同属「被约束逼出来的设计」（slug: `firecracker`）
- **Pivot Tracing** — Dynamic Causal Monitoring for Distributed Systems · Mace, Roelke, Fonseca · SOSP 2015 — 用 happened-before join 问出 Dapper 问不了的因果问题（此刻的开销到底是谁造成的），与已有的 Lamport 逻辑时钟同源（slug: `pivot-tracing`）

## AI 系统与推理基础设施
> 大模型进入生产后长出的一簇系统论文：显存层级、KV Cache 分页与计算/带宽解耦。和云原生一簇一样，核心都是「被硬件与 SLO 约束逼出来的设计」。
- **FlashAttention** — FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness · Dao, Fu, Ermon, Rudra, Ré (Stanford / CMU) · NeurIPS 2022 — 从 GPU HBM 与片上 SRAM 的带宽鸿沟出发，用分块（tiling）+ 在线 softmax 消除 O(N²) 中间矩阵读写，零近似大幅提速的软硬件协同教科书（arXiv:2205.14135，slug: `flash-attention`）
- **vLLM (PagedAttention)** — Efficient Memory Management for Large Language Model Serving with PagedAttention · Kwon, Li, Zhuang 等 (UC Berkeley) · SOSP 2023 — 把操作系统虚拟内存分页思想搬进 GPU KV Cache 管理，根治显存碎片并成倍拉高吞吐，现代大模型推理引擎的事实起点（arXiv:2309.06180，slug: `vllm-paged-attention`）
- **DistServe + Mooncake（分离式推理对读）** — DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving · Zhong 等 · OSDI 2024（arXiv:2401.09670）— 证明拆开算力密集的 Prefill 与显存带宽密集的 Decode 能消除互相干扰、倍增有效吞吐；**配 Mooncake: A KVCache-centric Disaggregated Architecture for LLM Serving（Qin 等 · USENIX FAST 2025 Best Paper，arXiv:2407.00079）对读**——把全集群闲置 CPU DRAM / SSD / RDMA 织成全局分布式 KV 池，用存储换算力（slug: `distserve-mooncake`）
