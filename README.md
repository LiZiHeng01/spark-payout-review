# 接单前核对表 · Spark 本地实验

[下载复现材料、8 条原始输入、对照日志和中文交付表](spark-review.zip) · [任务来源](https://github.com/XHToken/spark-ace-harness/issues/7)

用本地 Spark 读完两句公开条款，找出做完任务还可能拿不到钱的原因。打开 [演示](demo.html) 或依次看下方三张截图。压缩包中的原始记录和中文交付表 可直接核对。所有原帖都可能变动，快照不能证明任务仍有效或支持特定国家收款。

![第一步，从公开赛题看到模型误判](01.png)

第 1 条只有一个赢家。免费参赛和奖金可以同时成立。原始响应保留在日志里，规则更正会单独标记。

![第二步，隔离的空文件检查及真实报告](02.png)

工作流先在独立目录写入零字节对照文件，Harness 要求重试。宿主在同一路径写入完整报告并复检，再核验正式产物。生成页面时重新匹配文件散列、链接、证据句、分类和计数。

![第三步，八条结果](03.png)

## 复现

Windows x64，PowerShell 7，Git，npm，Python 3.10+。在单独空目录解压，保留 spark_entry 和旁边的 var 工作目录结构。未携带权重、依赖、个人资料或原始数据库。打开 demo.html 可离线查看。也可以在包含 spark_entry 的目录运行以下命令核对存档，仅读取本地文件并重建页面。

```powershell
pwsh -File ./spark_entry/run.ps1 -ReportOnly
```

重新推理会更新 output 和 demo.html。请在解压副本中操作。准备约 6 GB 可用空间，先读[官方模型卡](https://huggingface.co/XHToken/Spark-X2.6-1.7B-GGUF)。权重为 **1,768,720,512 字节，约 1.77 GB**。首次运行先不带批准参数，确认后才执行最后一行。已验证的缓存可放到 var/spark/models/Spark-X2.6-1.7B-Q4_K_M.gguf。安装环境还会获取开源工具、依赖和 23 MB 运行时。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --cache-dir .\var\pip requests
pwsh -File ./spark_entry/run.ps1 -Setup
# 确认下载并检查本机设备编号后再执行
pwsh -File ./spark_entry/run.ps1 -Setup -ApproveModel
```

默认设备 Vulkan1。其他机器可用 $env:RADAR_DEVICE='Vulkan0' 或 'none' 选择对应设备或 CPU，属于不同配置。模型校验由 Harness 在启动前执行。离线复跑命令为 `pwsh -File ./spark_entry/run.ps1`。如果首次下载中断，保留 .part；可在 spark_entry 里明确执行 `../.venv/Scripts/python.exe resume.py --approved` 续传，校验最终散列。

## 方法与边界

- 2026 年 12 月 23 日从本地公开信息缓存摘录 8 条，见 inputs.json。每条只把报价字段和两句原文交给模型。reference.json 是由 Codex 在试验前整理的主限制分类，用于核对。原文与作品的作者权利各归原权利人。没有重新分发模型或第三方代码。
- 入口 review.mjs 是本地 Node 宿主，导入 [SparkACEHarness Core 0.1.0](https://github.com/XHToken/spark-ace-harness/tree/45b8d5fa06f744e035667becd115bef1b1b212e1) 的模型校验、LlamaRuntime、registerDeliveryGate、deliverableProblem。读文件和写文件发出真实工具事件，模型仅做分类和证据选择。宿主做规则复核、报告写入和空文件修复。render.py 独立核对并展示结果。
- 最终一轮总耗时 48.448 秒，计时从宿主初始化开始，含验证、加载、八次推理与进程停止，止于参考分类比对，不含写报告、截图和首次下载。输出上限 180，温度 0，seed 42，关闭思考。环境、提示和用量见日志。不同硬件与软件可能改变输出和时间。
- 首轮中文提示原判 4/8，英文提示试验原判 1/8。最终沿用首轮中文提示，原判 4/8，规则复核后 8/8。保留 baseline 与 english 两次试验记录。样本用于调试，未独立验证，不能推断新任务表现。仅统计类别，未评价证据编号。规则可能误读否定、跨句条件和多个报价。复查所有异议并询问发布方能否向本人付款，工具不会接单或转账。
- [模型](https://huggingface.co/XHToken/Spark-X2.6-1.7B-GGUF/tree/547ea7e236a6021ff027eab8e393f1bc38b6de81) 首次经 Hugging Face 获取，断点从 ModelScope 同仓续传。核对 SHA-256 为 7abd9859c10924be3c583945456fa9b25d0569484876105a7b7376f7938fffb7。Harness 使用 Apache-2.0，模型、官方运行时与各网络来源遵循各自条款。项目由个人提出应用目标，OpenAI Codex 辅助编写、筛选公开摘录、调试、执行测试并整理图文。
