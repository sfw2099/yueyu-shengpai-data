# 月谕圣牌 — 原神幻想真境剧诗塔罗牌资源

![Cards](https://img.shields.io/badge/cards-22-blue)
![Source](https://img.shields.io/badge/source-原神WIKI-orange)

> 来自《原神》幻想真境剧诗的 22 张大阿卡那牌（月谕圣牌）高清图像与塔罗诗文数据。

## 内容

| 项目 | 数量 |
|------|------|
| 月谕圣牌 | 22 张 |
| 图像格式 | PNG（原始分辨率） |
| 数据格式 | JSON |

## 卡牌列表

| 序号 | 名称 | 序号 | 名称 |
|------|------|------|------|
| 1 | 魔法师 | 12 | 倒吊人 |
| 2 | 女祭司 | 13 | 死神 |
| 3 | 女皇 | 14 | 节制 |
| 4 | 皇帝 | 15 | 魔鬼 |
| 5 | 圣职者 | 16 | 塔 |
| 6 | 恋人 | 17 | 星 |
| 7 | 战车 | 18 | 月亮 |
| 8 | 力量 | 19 | 太阳 |
| 9 | 隐者 | 20 | 审判 |
| 10 | 命运之轮 | 21 | 世界 |
| 11 | 正义 | 22 | 愚者 |

## 文件结构

```
月谕圣牌/
├── 月谕圣牌.json      ← 包含全部卡牌数据的 JSON 文件
├── README.md           ← 本文件
└── images/
    ├── 魔法师.png
    ├── 女祭司.png
    ├── 女皇.png
    ...
    └── 愚者.png
```

## JSON 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `game` | string | 游戏名称（固定值：月谕圣牌） |
| `source` | string | 数据来源 URL |
| `total` | int | 卡牌总数（22） |
| `cards` | array | 卡牌列表 |
| cards[].`id` | int | 卡牌序号（1-22） |
| cards[].`name` | string | 卡牌名称 |
| cards[].`text` | string | 塔罗诗文 |
| cards[].`image_path` | string | 图像文件相对路径 |

## 数据来源

- 图像与文本来自 **原神WIKI_BWIKI_哔哩哔哩**
- 页面：[月谕圣牌](https://wiki.biligame.com/ys/月谕圣牌)
- 所有图像版权归 © 上海米哈游影铁科技有限公司 所有

## License

The data and code in this repository are provided for reference and research purposes only.
