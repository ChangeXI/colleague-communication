# colleague-communication

给需要与同事或跨团队协作的人使用的 Agent Skill。它把模糊请求整理成能向对方确认的问题，帮助写出范围清楚、有验收依据、责任分工可核对的工作消息。

它也用「人物光谱」为项目中的每个人建档：角色、影响力、参与度、沟通风格、决策偏好、在意点和冲突倾向，并帮用户划清自己的责任边界、判断哪些事值得主动多做。档案存在本地，不随技能发布。

## 安装

在支持 `.agents/skills` 的项目根目录执行以下命令，再在支持该目录的客户端里调用 `colleague-communication`。

```bash
git clone https://github.com/ChangeXI/colleague-communication.git .agents/skills/colleague-communication
```

也可以把仓库内容放入客户端使用的技能目录，文件夹名保留为 `colleague-communication`。入口是 [SKILL.md](SKILL.md)，八种可复制的消息模板见[场景与模板](references/scenarios.md)，七个维度见[人物光谱](references/persona-spectrum.md)，本地记忆格式见[记忆模板](references/memory-templates.md)。

## 隐私

本地记忆默认在工作区的 `memory/colleague-communication/`，内含真实人名和组织资料。请把这个目录加入 `.gitignore`，不要提交到公开仓库。人物光谱只记工作中可观察的行为，不记健康、家庭、宗教、政治倾向等敏感信息。

## 试用

> 用 `colleague-communication` 写一条可以发给同事的消息。对方希望周五前「整理一下数据」，没有说要交明细还是汇总，也没有说明谁验收。我想先问清楚，再确认排期。

> 我的上级交办了五个议题，帮我拆成定论清单，并告诉我哪些在我的责任边界内、哪些该交给协作单位。

## 方法参考

- [AI4SE/requirement_clarification](https://gitcode.com/AI4SE/requirement_clarification) 的缺口识别和选项式澄清。
- [gaoqingshang-skill](https://github.com/wanghoween-design/gaoqingshang-skill) 的场景式话术组织。
- [Architectural Decision Records](https://adr.github.io/) 的决策记录思路。
- Mendelow 权力-利益方格、PMBOK 参与度评估矩阵、Merrill & Reid 社交风格、SCARF、Thomas-Kilmann 冲突模式、Gabarro & Kotter《Managing Your Boss》，出处见[人物光谱](references/persona-spectrum.md#参考资料)。

## 许可证

本仓库使用 [MIT 许可证](LICENSE)。允许免费商用、修改和再分发。分发副本或实质性部分时须保留版权和许可声明。
