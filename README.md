# 小学英语词库（CN-Primary-School-Word-Bank）

面向开发者与 AI 读取的中国小学英语教材词表词库。覆盖 **1–6 年级上下册、184 本教材**（25 个教材版本、21 家出版社），共 **23,087 条词条**，去重后 **4,441 个词头**。

数据由 [WordAdventure（小狐狸背单词）](https://github.com/fangbb-coder/Word-Adventure) 项目整理并导出，底层词表来自国家中小学智慧教育平台公开教学资料，经教材维度重组为结构化 JSON，便于检索、过滤、批量导入和喂给模型做单词题、听写、造句等任务。

> 本仓库为纯数据仓库：没有构建步骤、没有依赖、下载即用。

## 数据概览

| 指标 | 数量 |
| --- | --- |
| 教材 | 184 本（1–6 年级，上 / 下册，25 个版本，21 家出版社） |
| 词条 | 23,087 条 |
| 去重词头 | 4,441 个（按「小写 + 去掉所有非字母字符」归并） |
| 单元 | 1,469 个（每册 3–20 个） |
| 含音标词条 | 2,653 条（其余 20,434 条音标为空，属原教材未标注） |

按年级分布：

| 年级 | 教材册数 | 词条数 |
| --- | --- | --- |
| 一年级 | 2 | 97 |
| 二年级 | 2 | 109 |
| 三年级 | 49 | 7,081 |
| 四年级 | 49 | 6,345 |
| 五年级 | 43 | 5,324 |
| 六年级 | 39 | 4,131 |
| **合计** | **184** | **23,087** |

覆盖的教材版本包括：人教版（主编：苗兴伟 / 吴欣）、人教新起点（一年级起点）、人教大同版、北师大版、外研社版（主编：张祖春 / 刘兆义 / 孙有中）、译林版、沪教版、冀教版、川教版、教科版（主编：龚亚夫）、鲁科版、鲁教湘教版、接力社版、科普版、辽宁师大版、闽教版、清华大学版、湘少版、陕旅版、北京版、重庆大学版、粤教沪外教版等。

## 文件清单

| 文件 | 内容 |
| --- | --- |
| `catalog.json` | 教材清单：年级、册别、版本、出版社、审定年度、词数、单元数、对应分册文件路径 |
| `by-textbook/*.json` | 每册教材的单元与词表，共 184 个文件；文件名形如 `六年级上册-译林版-32d2e60a-be5a-4c1c-92d6-8b99e00f6db3.json`（年级册别-版本-教材完整 id），少数教材用可读 id，如 `二年级上册-人教新起点（一年级起点）-pep_xqd_2a.json` |
| `words.jsonl` | 全量词条，一行一条 JSON（JSON Lines），适合检索、过滤、批量导入 |
| `unique-words.json` | 按词头去重后的词表，含多种拼写、释义、音标、出现年级与教材数 |

所有文件均为 UTF-8 编码。

## 字段说明

### `words.jsonl` 词条字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `word` | string | 单词或短语原文 |
| `meaning` | string | 中文释义 |
| `phonetic` | string | 音标，可能为空串（原教材未标注） |
| `grade` | string | 年级，如「三年级」 |
| `volume` | string | 册次，「上册」/「下册」 |
| `version` | string | 教材版本，如「译林版」 |
| `publisher` | string | 出版社，如「译林出版社」 |
| `unit` | number | 单元序号 |
| `unitName` | string | 单元名，如「Unit 3」 |
| `difficulty` | number | 难度，取值 1–4 |
| `textbookId` | string | 教材 id，与 `catalog.json` 的 `id` 对应 |

### `catalog.json` 条目字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `id` | string | 教材 id（多数为 UUID 前缀型标识，少数为可读 id 如 `pep_xqd_2a`） |
| `grade` / `volume` | string | 年级、册次 |
| `version` / `publisher` | string | 教材版本、出版社 |
| `year` | string | 审定年度，部分教材为空字符串 |
| `wordCount` | number | 该册词条数 |
| `unitCount` | number | 该册单元数 |
| `wordsFile` | string | 对应分册文件路径（相对仓库根目录） |

### `by-textbook/*.json` 结构

```json
{
  "textbook": { "id": "...", "grade": "...", "volume": "...", "version": "...", "publisher": "...", "year": "...", "platform": "..." },
  "units": [ { "unit": 1, "name": "Unit 1", "count": 9 } ],
  "words": [ { "word": "father", "meaning": "父亲；爸爸", "phonetic": "/ˈfɑːðə(r)/", "unit": 1, "unitName": "Unit 1", "difficulty": 3 } ]
}
```

`units` 是该册的单元目录（序号、名称、词数），`words` 是词条数组，单条只带 `word` / `meaning` / `phonetic` / `unit` / `unitName` / `difficulty`，年级册次版本信息从 `textbook` 继承。

### `unique-words.json` 词头字段

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `word` | string | 归一化后的词头 |
| `spellings` | string[] | 该词头出现过的全部写法（大小写、简写变体） |
| `meanings` | string[] | 对应的全部中文释义 |
| `phonetics` | string[] | 对应的全部音标（可能为空数组） |
| `grades` | string[] | 出现过的年级 |
| `versions` | string[] | 出现过的教材版本 |
| `textbookCount` | number | 收录该词头的教材册数 |
| `occurrences` | number | 在全量词条中的出现次数 |

## 下载

```bash
git clone https://github.com/fangbb-coder/CN-Primary-School-Word-Bank.git
cd CN-Primary-School-Word-Bank
```

也可以在 GitHub 网页端 Code → Download ZIP，或直接取原始文件，例如：

```
https://raw.githubusercontent.com/fangbb-coder/CN-Primary-School-Word-Bank/main/words.jsonl
```

## 使用示例

Python（按年级 / 版本 / 单元过滤）：

```python
import json

with open("words.jsonl", encoding="utf-8") as f:
    for line in f:
        w = json.loads(line)
        if w["grade"] == "四年级" and w["version"] == "译林版" and w["unit"] == 3:
            print(w["word"], w["meaning"], w["phonetic"])
```

Node.js：

```js
const fs = require("fs");
const words = fs.readFileSync("words.jsonl", "utf8")
  .trim().split("\n")
  .map((l) => JSON.parse(l));

const grade5 = words.filter((w) => w.grade === "五年级");
console.log(grade5.length);
```

配合 `unique-words.json` 做去重词表或高频词统计：

```python
import json

data = json.load(open("unique-words.json", encoding="utf-8"))
common = [d for d in data if d["textbookCount"] >= 5]
common.sort(key=lambda d: d["textbookCount"], reverse=True)
print([d["word"] for d in common[:20]])
```

使用建议：

- 做单词检索或题库：直接用 `words.jsonl`，按 `grade` / `version` / `unit` 过滤。
- 做去重词表或词频：用 `unique-words.json`，`textbookCount` 越大表示多个版本都收录。
- 上下文窗口有限时不要整包塞给模型：先给 `catalog.json`，再按需加载 1–2 个分册文件。
- 音标存在空值，属于原教材未标注，不要臆造补全。
- 同一词头在不同教材中释义可能不同（例如 `one` = 一 / 1 /（用于代替…）），按教材维度使用，不要跨教材混用释义。

## 数据来源与许可

| 来源 | 用途 | 说明 |
| --- | --- | --- |
| 国家中小学智慧教育平台公开教学资料 | 教材词表原文 | 教学用途 |
| [WordAdventure](https://github.com/fangbb-coder/Word-Adventure) | 教材维度重组、字段规范与导出 | 本仓库由该项目导出 |

词表内容仅供学习与教学使用。本仓库以 [MIT 许可](LICENSE) 发布，许可证全文见仓库根目录的 `LICENSE` 文件（Copyright (c) 2026 fangbb-coder）。需要说明的是，词表内容整理自上表所列公开教学资料，相关权利归原教材出版方及相应权利人所有；本许可声明针对本仓库的整理与发布成果，不涉及教材原文及其相关权利。

## 欢迎下载使用，也欢迎提意见

本仓库面向所有人开放：**欢迎下载、直接使用**（做单词应用、背单词工具、题库、听写、造句练习、给模型做 few-shot 或检索增强等都可以）。

也**非常欢迎提意见和纠错**，以下几种方式都欢迎：

- **Issue**：发现词条、释义、音标、教材归属有错，或希望补充新的教材版本、提出字段扩展建议，都可以开 issue 说明。
- **Pull Request**：想直接改数据或改这份 README，请开 PR；改 `words.jsonl` / `by-textbook/*.json` 时请保持原有字段结构和编码，PR 描述里写清改动内容即可。

特别欢迎反馈的几类问题：

1. **勘误**：哪个词条错了、释义不准、音标缺失或标错。
2. **补全**：还有哪些主流教材版本（如外研社版新教材、其他地区版本）值得补进来。
3. **字段需求**：是否需要词性、例句、词频、难度星级、音频链接等字段，方便大家按需二次加工。
4. **使用场景**：你在拿这份词库做什么，欢迎开 issue 分享用法，也方便我们据此优化数据形态。

提意见请优先用 Issue，讨论具体数据改动再开 PR；任何形式的反馈都很 appreciated 🙏

## 免责声明

词表来自公开教学资料整理，可能存在识别或转录误差；音标缺失为原教材未标注所致。请以上市教材原书为准。
