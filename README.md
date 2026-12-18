# XuanYing

一个容纳中外风物雅称的数据库。本项目以工具定义为核心，不设除工具以外的任何冗余功能，力求简单、易用、内容足够全面。
本项目的数据库更新不会太快，因本人需要逐条校对真实古籍中的原文，故每条上传数据库的条目都是经得起核验的。但也不排除完全没有错误。如有问题，还望各位及时指出，我来改正。

## 下载

- App：[Releases](https://github.com/Miss-commy/XuanYing/releases)
- 数据：[data.json](data.json)

## 数据

```json
{
  "version": "2026-12-18c",
  "items": [
    {
      "n": "冬",
      "cat": "四季",
      "py": "D",
      "mean": "四时尽也。冬之为言终也。",
      "src": "《说文解字》",
      "al": [
        {"t": "三冬", "s": "唐·杜甫《遣兴五首之二》：「蛰龙三冬卧，老鹤万里心。」", "c": "cn"}
      ]
    }
  ]
}
```

字段：`n` 本名 · `cat` 类 · `py` 拼音首字母 · `mean` 原意 · `src` 原意出处 ·
`al` 雅称数组（`t` 名 · `s` 出处/引文 · `c` 国别 cn/jp）。

## 许可

- 代码：Apache License 2.0 —— 见 [LICENSE](LICENSE)
- 数据（data.json 等条目数据）：CC BY 4.0 —— 见 [LICENSE-DATA](LICENSE-DATA)
- 字体：霞鹜文楷，SIL Open Font License 1.1（见 App 内 assets/font/OFL.txt）
