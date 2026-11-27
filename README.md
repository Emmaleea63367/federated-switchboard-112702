# 联邦单点登录试切放行与回退

大厅的应用、联邦身份方与主体登记处各保留自己的记录。声明是签发方已核验的演练事实，材料不含 JWT、真实账号和网络身份服务。使用群组按应用发布时的划分提供。

资料中的对象、身份及记录均为虚构。各来源使用 UTF-8 JSON Lines，一行是一个原始对象。`seq` 是全局到达序号，按演练资料的可知顺序排列。事实发生时刻、确认时刻与适用时段以同行中的独立字段为准，用相对演练起点的整数分钟表达。JSON `null` 保留来源的缺省或未确认值。除非来源明确使用相同标识，编号只在所属来源和实体域内有意义。

## 来源

- `sources/registry.jsonl`　联邦登记处按 identifier 提供 issuer、subject 及已确认时的 person，rev 是登记版本。
- `sources/apps.jsonl`　应用注册方的声明接受范围，cohorts 为发布范围，required 为此版本理解的声明名，revision 是应用配置。
- `sources/observations.jsonl`　真实解释结果的合成抄本，actions 是应用观察到的动作，claims 中缺字段与字段为空保留为不同原始事实。
- `sources/trust.jsonl`　身份方的应用信任状态。cohort 与 entrance 区分实际生效边界。
- `sources/releases.jsonl`　应用的实际切换回报。asked 是负责人申请版本，running 为观测到启用版本，空值表示未确认。

## 查看记录

使用 Python 3.11.2 标准库，无需安装第三方包。以下命令列出可读取的来源、查看单个来源记录并检查资料格式。读取命令按输入顺序输出 JSON，可通过 `--through` 限制已到达的记录。

```bash
python3 source_records.py
python3 source_records.py registry
python3 -m unittest discover -s tests -v
```
