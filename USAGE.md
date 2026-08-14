# 📚 新传论文精读Skill 使用指南

## 快速开始

### 1. 基础使用流程

```
第一步：准备论文 → 第二步：填充数据 → 第三步：生成报告 → 第四步：导出分享
```

### 2. 数据填充方式

#### 方式A：手动填充JSON
1. 打开 `templates/paper-reading-template.json`
2. 按照结构填入论文信息
3. 保存文件

#### 方式B：使用HTML表单（推荐）
1. 打开 `templates/paper-reading-report.html`
2. 在浏览器中打开该文件
3. 填入论文信息
4. 点击"生成报告"

#### 方式C：API接口（开发者）
```bash
POST /api/paper-reading/create
Content-Type: application/json

{
  "titleZh": "论文中文题目",
  "titleEn": "Paper English Title",
  "authors": [...],
  ...
}
```

---

## 详细字段说明

### 📖 基本信息 (Basic Info)

| 字段 | 类型 | 说明 | 示例 |
|------|------|------|------|
| `titleZh` | string | 论文中文标题 | "社交媒体时代的舆论极化现象研究" |
| `titleEn` | string | 论文英文标题 | "Public Opinion Polarization in the Social Media Era" |
| `authors` | array | 作者列表 | 见下表 |
| `year` | number | 发表年份 | 2024 |
| `journalName` | string | 期刊名称 | "新闻学研究" |
| `field` | string | 研究领域 | "舆论研究"、"新媒体研究" |
| `keywords` | array | 关键词 | ["舆论", "社交媒体", "极化"] |
| `abstract` | string | 摘要 | 论文摘要内容 |

#### 作者信息结构
```json
{
  "name": "张三",
  "affiliation": "北京大学新闻与传播学院",
  "role": "author"
}
```

---

### 🎯 内容分析 (Content Analysis)

#### 研究问题 (Research Questions)
```json
{
  "id": "RQ1",
  "question": "社交媒体如何影响舆论的极化程度？",
  "importance": "理论意义：揭示新媒体传播规律；实践意义：指导舆论治理"
}
```

#### 理论框架 (Theoretical Framework)
```json
{
  "mainTheories": [
    "议程设置理论",
    "沉默的螺旋理论",
    "回声室效应理论"
  ],
  "conceptualModels": [
    "舆论极化模型",
    "信息流动模型"
  ],
  "theoreticalContribution": "整合多个理论，提出新的舆论极化分析框架"
}
```

#### 研究方法 (Methodology)
```json
{
  "type": "empirical",
  "approach": "混合方法研究",
  "sample": {
    "size": 2000,
    "description": "微博和抖音用户"
  },
  "dataCollection": "问卷调查、大数据爬取",
  "dataAnalysis": "统计分析、内容分析、网络分析"
}
```

**方法类型说明：**
- `empirical` - 实证研究（问卷、实验等）
- `qualitative` - 质性研究（访谈、个案等）
- `theoretical` - 理论研究（文献分析等）

#### 主要发现 (Key Findings)
```json
{
  "finding": "社交媒体加剧了舆论极化",
  "evidence": "基于2000份问卷的统计分析结果",
  "significance": "揭示了新媒体时代舆论环境的变化特征"
}
```

---

### ⚖️ 批判性分析 (Critical Analysis)

#### 优势 (Strengths)
```json
{
  "aspect": "理论创新",
  "description": "首次将议程设置理论与极化理论结合，形成新的分析框架"
}
```

#### 局限性 (Limitations)
```json
{
  "aspect": "样本代表性",
  "description": "仅调查城市用户，缺乏农村地区数据",
  "impact": "研究结论的适用范围受限"
}
```

#### 后续研究方向 (Future Directions)
```json
{
  "direction": "跨平台舆论传播研究",
  "rationale": "进一步探索不同平台之间的舆论流动特征"
}
```

---

### 💡 应用价值 (Application Value)

#### 实践意义 (Practical Implications)
```json
{
  "area": "舆论治理",
  "implication": "为政府部门提供舆论监测和引导的科学依据"
}
```

#### 相关研究 (Related Papers)
```json
{
  "title": "关于社交媒体影响的研究",
  "authors": "李四等",
  "year": 2023,
  "relevance": "同样研究社交媒体影响，但从受众心理角度切入"
}
```

---

### 📝 阅读笔记 (Reading Notes)

```json
{
  "personalReflections": "这篇论文对我的启发是...",
  "discussionPoints": [
    "研究中如何定义'极化'的？",
    "样本是否代表全体社交媒体用户？"
  ],
  "researchInspiration": "基于此研究，我想进一步探索..."
}
```

---

## 🎨 网页报告功能

### 基础功能
- ✅ 自动排版：美观的渐变设计
- ✅ 响应式：自适应所有设备
- ✅ 打印优化：可打印为PDF
- ✅ 信息完整：涵盖论文研究的全过程

### 高级功能（开发中）
- 📊 数据可视化：生成图表和统计图
- 🔗 引文链接：自动生成参考文献
- 💾 云端存储：保存到GitHub/云服务
- 📤 多格式导出：PDF、Word、HTML

---

## 📋 完整填写示例

### 论文案例：社交媒体与舆论极化

```json
{
  "paperReading": {
    "basicInfo": {
      "titleZh": "社交媒体时代的舆论极化现象研究",
      "titleEn": "Public Opinion Polarization in the Social Media Era: A Study of Weibo and Douyin",
      "authors": [
        {
          "name": "张三",
          "affiliation": "北京大学新闻与传播学院",
          "role": "author"
        },
        {
          "name": "李四",
          "affiliation": "清华大学新闻与传播学院",
          "role": "author"
        }
      ],
      "publicationInfo": {
        "journalName": "新闻学研究",
        "journalAbbr": "JCS",
        "year": 2024,
        "volume": "45",
        "issue": "3",
        "pages": "45-67",
        "doi": "10.13495/j.cnki.cjjc.2024.03.004"
      },
      "field": "舆论研究、新媒体研究",
      "keywords": ["舆论极化", "社交媒体", "议程设置", "信息过滤"],
      "abstract": "在社交媒体高度发达的今天，舆论极化现象日益突出。本研究通过对微博和抖音用户的问卷调查和大数据分析，揭示了社交媒体对舆论极化的影响机制..."
    },
    "contentAnalysis": {
      "researchQuestions": [
        {
          "id": "RQ1",
          "question": "社交媒体使用与舆论极化程度之间的关系如何？",
          "importance": "理论意义：揭示新媒体传播规律；实践意义：指导舆论治理"
        },
        {
          "id": "RQ2",
          "question": "不同平台的算法机制如何影响用户的信息获取和态度形成？",
          "importance": "深化对信息茧房和回声室的理解"
        }
      ],
      "theoreticalFramework": {
        "mainTheories": [
          "议程设置理论（Agenda-Setting Theory）",
          "沉默的螺旋理论（Spiral of Silence）",
          "回声室效应理论（Echo Chamber Effect）",
          "信息获取理论（Information Seeking Theory）"
        ],
        "conceptualModels": [
          "社交媒体舆论极化模型",
          "用户信息获取决策模型"
        ],
        "theoreticalContribution": "整合多个经典传播学理论，构建新媒体时代舆论极化的分析框架，创新性地引入平台算法因素"
      },
      "methodology": {
        "type": "empirical",
        "approach": "混合方法研究（定量问卷+大数据分析+质性访谈）",
        "sample": {
          "size": 2000,
          "description": "来自微博和抖音的活跃用户，年龄18-65岁，覆盖一二三线城市"
        },
        "dataCollection": "在线问卷调查、平台数据爬取、深度访谈",
        "dataAnalysis": "SPSS统计分析、Python大数据挖掘、NVivo质性编码分析"
      },
      "keyFindings": [
        {
          "finding": "社交媒体使用频率与舆论极化程度呈正相关（r=0.72, p<0.001）",
          "evidence": "基于2000份有效问卷的Pearson相关分析",
          "significance": "验证了理论假设，提供了量化证据"
        },
        {
          "finding": "算法推荐机制是加剧舆论极化的关键因素",
          "evidence": "通过对100万条微博数据的网络分析，发现用户评论呈现明显的极端化分布",
          "significance": "揭示了舆论极化的技术机制"
        },
        {
          "finding": "受教育程度高的用户更易陷入信息茧房",
          "evidence": "质性访谈中多位受过高等教育的受访者都认可这一点",
          "significance": "颠覆传统认知，提出了新的研究方向"
        }
      ]
    },
    "criticalAnalysis": {
      "strengths": [
        {
          "aspect": "理论创新",
          "description": "首次系统地将多个传播学理论整合，形成新的分析框架"
        },
        {
          "aspect": "方法多元",
          "description": "采用定量、定性、大数据相结合的方法，数据充分"
        },
        {
          "aspect": "现实意义重大",
          "description": "针对当代重要的社会问题，具有很强的应用价值"
        }
      ],
      "limitations": [
        {
          "aspect": "样本代表性",
          "description": "主要调查城市用户，缺乏农村地区数据",
          "impact": "研究结论可能不适用于全国范围"
        },
        {
          "aspect": "时间限制",
          "description": "仅收集了6个月的数据，可能无法反映长期趋势",
          "impact": "需要进行纵向研究来验证"
        },
        {
          "aspect": "平台局限",
          "description": "仅研究了微博和抖音，缺乏对其他平台的分析",
          "impact": "难以得出普遍性结论"
        }
      ],
      "futureDirections": [
        {
          "direction": "跨国比较研究",
          "rationale": "探索不同国家和文化背景下的舆论极化差异"
        },
        {
          "direction": "纵向追踪研究",
          "rationale": "长期跟踪用户态度变化，验证因果关系"
        },
        {
          "direction": "干预策略研究",
          "rationale": "如何通过管理和教育手段减缓舆论极化"
        }
      ]
    },
    "applicationValue": {
      "practicalImplications": [
        {
          "area": "舆论治理",
          "implication": "为政府部门提供科学的舆论监测和引导方案"
        },
        {
          "area": "平台管理",
          "implication": "为社交媒体平台改进算法推荐机制提供参考"
        },
        {
          "area": "用户教育",
          "implication": "提高用户媒体素养，防止陷入信息茧房"
        }
      ],
      "policyRelevance": [
        {
          "policy": "网络舆论管理政策",
          "relevance": "提供了数据支撑和实证依据"
        },
        {
          "policy": "信息安全和网络治理",
          "relevance": "有助于完善相关法律法规"
        }
      ],
      "relatedPapers": [
        {
          "title": "社交媒体与政治参与：微观机制研究",
          "authors": "王五等",
          "year": 2023,
          "relevance": "从政治参与角度研究社交媒体的影响，可与本研究相互补充"
        },
        {
          "title": "算法推荐的社会���果研究",
          "authors": "刘六",
          "year": 2024,
          "relevance": "深入探讨了算法机制的社会影响，与本研究的发现相一致"
        }
      ]
    },
    "readingNotes": {
      "personalReflections": "这篇论文给我的最大启发是，舆论极化不仅是内容和观点的差异，更重要的是技术和平台机制的推波助澜。这提示我们在研究社会现象时，必须重视技术因素的作用。同时，论文也给了我启发，如何将宏观的社会问题与微观的用户行为联系起来。",
      "discussionPoints": [
        "研究中如何定义'极化'的？相比国外研究是否有文化差异？",
        "样本是否能代表全体社交媒体用户？农村用户是否有不同的极化方式？",
        "算法推荐对不同教育背景用户的影响是否一样？",
        "如何区分舆论极化和观点多元化？"
      ],
      "researchInspiration": "基于此研究，我想进一步探索：1）疫情等公共事件对舆论极化的影响；2）如何通过算法改进来缓解极化；3）极化用户的认知偏差机制。"
    },
    "metadata": {
      "readingDate": "2024-08-14",
      "reader": "张同学",
      "readingTime": 240,
      "rating": 9,
      "status": "completed"
    }
  }
}
```

---

## 🚀 生成网页报告的步骤

### 方法1：直接使用HTML模板

1. **打开模板文件**
   ```bash
   open templates/paper-reading-report.html
   ```

2. **在浏览器中编辑**
   - 可直接在HTML中修改内容
   - 或在JavaScript中调用 `initializePaperData()` 函数

3. **打印为PDF**
   - 按 `Ctrl+P`（Windows）或 `Cmd+P`（Mac）
   - 选择"保存为PDF"

### 方法2：使用Python脚本生成（开发中）

```python
from paper_reading_generator import PaperReportGenerator

# 从JSON模板加载数据
generator = PaperReportGenerator('templates/paper-reading-template.json')

# 生成HTML报告
generator.generate_html('output/report.html')

# 生成PDF报告
generator.generate_pdf('output/report.pdf')

# 生成Markdown版本
generator.generate_markdown('output/report.md')
```

---

## 💾 文件管理

### 推荐的文件结构
```
1jubilant-octo-sniffle/
├── README.md                          # 项目说明
├── paper-reading-skill.md             # Skill文档
├── USAGE.md                           # 本文件
├── templates/
│   ├── paper-reading-template.json    # 数据模板
│   └── paper-reading-report.html      # 网页模板
├── examples/                          # 示例论文
│   ├── example-01-social-media.json   # 示例数据
│   └── example-01-report.html         # 示例报告
├── output/                            # 生成的报告
│   ├── 2024-08-14-report-1.html
│   ├── 2024-08-14-report-1.pdf
│   └── ...
└── scripts/                           # 工具脚本（可选）
    └── generate_report.py
```

---

## 🎓 最佳实践建议

### ✅ DO（推荐做法）

1. **深度思考**
   - 不仅复述论文内容，要加入自己的批判性思考
   - 在"局限性"和"后续方向"中体现创新视角

2. **详细记录**
   - 重要观点用引号标记
   - 记录具体的数据和研究发现
   - 包括作者的主要论证逻辑

3. **关联拓展**
   - 在"相关研究"中列出3-5篇关联论文
   - 思考跨学科的启示（如社会学、心理学视角）

4. **定期更新**
   - 读后立即填写，趁热打铁
   - 定期回顾，补充新的思考

### ❌ DON'T（避免做法）

1. **简单摘要**
   - 不要只是复制论文摘要
   - 要有自己的理解和分析

2. **不完整记录**
   - 不要遗漏重要的研究方法细节
   - 不要忽视论文的局限性

3. **孤立学习**
   - 不要只关注单篇论文
   - 要建立论文之间的知识网络

4. **忽视实践**
   - 不要忽视论文的应用价值
   - 要思考学以致用

---

## ❓ 常见问题

### Q1: 如何快速填写大量论文？
**A:** 
- 可考虑开发批量导入功能
- 或使用AI辅助填写关键信息
- 后续版本会支持从PDF自动抽取

### Q2: 能否与其他研究工具集成？
**A:**
- 可导入Zotero、Mendeley的元数据
- 可导出到Notion、Obsidian笔记系统
- 支持与文献管理软件的数据同步

### Q3: 如何分享报告？
**A:**
- 生成HTML文件，可直接分享
- 导出PDF，便于打印和存档
- 可部署到网页服务器，生成可访问链接
- 支持发送邮件

### Q4: 隐私和数据安全如何保障？
**A:**
- 所有数据存储在本地或用户自己的GitHub
- 不涉及第三方数据服务
- 用户完全控制数据

---

## 📞 获取帮助

- 📖 查看示例：`examples/` 文件夹
- 🐛 报告问题：提交Issue
- 💡 功能建议：讨论区讨论
- 📧 联系方式：见README.md

---

**祝您使用愉快！** 🎉
