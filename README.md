# colleague-communication

给需要与同事或跨团队协作的人使用的 Agent Skill。它把模糊请求整理成能向对方确认的问题，帮助写出范围清楚、有验收依据、责任分工可核对的工作消息。

## 安装

在支持 `.agents/skills` 的项目根目录执行以下命令，再在支持该目录的客户端里调用 `colleague-communication`。

```bash
git clone https://github.com/ChangeXI/colleague-communication.git .agents/skills/colleague-communication
```

也可以把仓库内容放入客户端使用的技能目录，文件夹名保留为 `colleague-communication`。入口是 [SKILL.md](SKILL.md)，八种可复制的消息模板见[场景与模板](references/scenarios.md)。

## 试用

> 用 `colleague-communication` 写一条可以发给同事的消息。对方希望周五前「整理一下数据」，没有说要交明细还是汇总，也没有说明谁验收。我想先问清楚，再确认排期。

## 方法参考

- [AI4SE/requirement_clarification](https://gitcode.com/AI4SE/requirement_clarification) 的缺口识别和选项式澄清。
- [gaoqingshang-skill](https://github.com/wanghoween-design/gaoqingshang-skill) 的场景式话术组织。
- [Architectural Decision Records](https://adr.github.io/) 的决策记录思路。

## 许可证

本仓库使用 [MIT 许可证](LICENSE)。允许免费商用、修改和再分发。分发副本或实质性部分时须保留版权和许可声明。
