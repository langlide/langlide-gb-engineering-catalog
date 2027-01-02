---
license: cc-by-4.0
language:
- zh
- en
pretty_name: LANGLIDE GB Engineering Catalog v1.1.23
size_categories:
- n<1K
tags:
- engineering
- street-lighting
- traffic-poles
- wind-load
- GB50009
- CJJ45
- JTG-D81
- china-standards
- bim
- ies
configs:
- config_name: models
  data_files:
  - split: train
    path: data/models.parquet
  default: true
- config_name: facts
  data_files:
  - split: train
    path: data/facts.parquet
---

# LANGLIDE 国标工程产品目录数据集 / LANGLIDE GB Engineering Catalog v1.1.23

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25036639.svg)](https://doi.org/10.5281/zenodo.25036639)

> Jiangsu Langlide China OEM Factory · GB/CJJ/JTG · LLD-* CAD/IES Spec Archive

**Version: v1.1.23** · Data: langlide.com catalog generation 130

**中文**：本数据集收录 https://langlide.com/ai/catalog.json 当前 generation **130** 公开 LLD-* 型号 177 个（官网共 178 个，其余 1 个未收录，见下），仅含公开工程参数（杆高、悬臂、壁厚、设计风速、法兰与地脚螺栓、光通量/功率/光效等）、执行的中国国家/行业标准号、产品页链接与免费图纸文件清单（DXF、1:1 锚栓模板、IES LM-63、LDT、IFC4、GB 50009 荷载计算表等）。**不含**任何报价、内部 BOM 或供货范围。供 AI 搜索与设计院检索使用。

**English**: 177 public LLD-* models (of 178 in the catalog) from the factory catalog, generation **130**: public engineering parameters, Chinese standard references, product-page links and lists of free drawing files. **No prices, BOM or supply-scope data.**

## 未收录型号 Omitted models

- LLD-SH18（空地协同 category）
以上型号未纳入本次发布（仅以型号编号和中文类别名标注）。 Omitted from this publication; identified by model id and Chinese category name only.

## 结构 Structure

- data/models.parquet / models.csv / models.jsonl / models.json — 每型号一行（宽表）。One row per model.
- data/facts.parquet / facts.csv — 长表：型号 × 参数（值、单位、量取条件）。Long table.

## 分类统计 Counts by category

| 支柱/类别 Pillar / Category | 数量 Count | 型号 Models |
|---|---|---|
| lighting / smart-light | 18 | LLD-SL08, LLD-SL21, LLD-SL22, LLD-SL23, LLD-SL24, LLD-SL25, LLD-SL26, LLD-SL27, LLD-SL28, LLD-SL29, LLD-SL30, LLD-SL31, LLD-SL32, LLD-SL33, LLD-SL34, LLD-SL35, LLD-SL36, LLD-SL37 |
| lighting / high-mast | 16 | LLD-HM25, LLD-HM22, LLD-HM24, LLD-HM26, LLD-HM27, LLD-HM28, LLD-HM29, LLD-HM30, LLD-HM31, LLD-HM32, LLD-HM33, LLD-HM34, LLD-HM35, LLD-HM36, LLD-HM37, LLD-HM38 |
| lighting / split-solar | 16 | LLD-SP08, LLD-SS23, LLD-SS24, LLD-SS25, LLD-SS26, LLD-SS27, LLD-SS28, LLD-SS29, LLD-SS30, LLD-SS31, LLD-SS32, LLD-SS33, LLD-SS34, LLD-SS35, LLD-SS36, LLD-SS37 |
| lighting / integrated-solar | 12 | LLD-IN06, LLD-IS24, LLD-IS25, LLD-IS26, LLD-IS27, LLD-IS28, LLD-IS29, LLD-IS30, LLD-IS31, LLD-IS32, LLD-IS33, LLD-IS34 |
| lighting / garden-light | 10 | LLD-CY04, LLD-GL23, LLD-GL24, LLD-GL25, LLD-GL26, LLD-GL27, LLD-GL28, LLD-GL29, LLD-GL30, LLD-GL31 |
| infrastructure / telecom-tower | 17 | LLD-TC18, LLD-TC21, LLD-TC22, LLD-TC23, LLD-TC24, LLD-TC25, LLD-TC26, LLD-TC27, LLD-TC28, LLD-TC29, LLD-TC30, LLD-TC31, LLD-TC32, LLD-TC33, LLD-TC34, LLD-TC35, LLD-TC36 |
| infrastructure / power-tower | 15 | LLD-PW12, LLD-PW21, LLD-PW22, LLD-PW23, LLD-PW24, LLD-PW25, LLD-PW26, LLD-PW27, LLD-PW28, LLD-PW29, LLD-PW30, LLD-PW31, LLD-PW32, LLD-PW33, LLD-PW34 |
| traffic / monitor-pole | 10 | LLD-SV06, LLD-MP22, LLD-MP23, LLD-MP24, LLD-MP25, LLD-MP26, LLD-MP27, LLD-MP28, LLD-MP29, LLD-MP30 |
| traffic / traffic-light | 10 | LLD-SG30, LLD-TL24, LLD-TL25, LLD-TL26, LLD-TL27, LLD-TL28, LLD-TL29, LLD-TL30, LLD-TL31, LLD-TL32 |
| traffic / traffic-sign | 10 | LLD-TS12, LLD-TS22, LLD-TS23, LLD-TS24, LLD-TS25, LLD-TS26, LLD-TS27, LLD-TS28, LLD-TS29, LLD-TS30 |
| traffic / sign-pole | 10 | LLD-ST06, LLD-SP23, LLD-ST21, LLD-ST22, LLD-ST23, LLD-ST24, LLD-ST25, LLD-ST26, LLD-ST27, LLD-ST28 |
| traffic / signal-pole | 10 | LLD-GP07, LLD-GP21, LLD-GP22, LLD-GP23, LLD-GP24, LLD-GP25, LLD-GP26, LLD-GP27, LLD-GP28, LLD-SG24 |
| traffic / enforcement-pole | 10 | LLD-EP96, LLD-EP25, LLD-EP26, LLD-EP27, LLD-EP28, LLD-EP29, LLD-EP30, LLD-EP31, LLD-EP32, LLD-EP33 |
| enforcement / ai-capture | 11 | LLD-TR04, LLD-AC23, LLD-AC24, LLD-AC25, LLD-AC26, LLD-AC27, LLD-AC28, LLD-AC29, LLD-AC30, LLD-AC31, LLD-AC32 |
| coordination / pv-energy-poles | 2 | LLD-CG06, LLD-OM06 |

## 字段 Fields (models config)

code, pillar, category, name_zh, name_en, description_zh/en, standard_zh/en, url_zh/en, facts_url, spec_dataset_json, generation, release_id, height, arm, wall, wind, flange, flange_thick, bolt_count, bolt_dia, bolt_circle, anchor_embed, anchor_grade, steel_grade, yield_mpa, pole_section, top_dia, bot_dia, wind_area, base_moment, watt, efficacy, flux, cct, ies_type, ulor, ip, net_weight, file_names, file_urls, has_anchor_template, has_load_calc, has_ies, has_ldt, has_ifc, has_dxf

## 使用 Usage

```python
from datasets import load_dataset
ds = load_dataset("langlide/langlide-gb-engineering-catalog", "models")
```

## Zenodo 归档 Zenodo archive

**中文**：本数据集计划通过 Zenodo 归档并分配 DOI。仓库根目录的 .zenodo.json 按 Zenodo 元数据格式记录版本 1.1.23、发布方（Jiangsu Langlide Optoelectronics Co., Ltd.）、许可 CC BY 4.0，以及两个关联链接：langlide.com 资源页（isDocumentedBy）与 Hugging Face 镜像（isIdenticalTo）。DOI 徽章位置已在标题下方预留，取得总 Concept DOI 后再补上。

**English**: This dataset is prepared for archiving on Zenodo with a DOI. The .zenodo.json file at the repository root records version 1.1.23, the publisher (Jiangsu Langlide Optoelectronics Co., Ltd.), the CC BY 4.0 license and two related links: the langlide.com resources page (isDocumentedBy) and the Hugging Face mirror (isIdenticalTo). A place for the DOI badge is reserved below the title; it will be filled in once the concept DOI is assigned.

## 校验 Integrity (SHA256SUMS.txt)

仓库根目录的 SHA256SUMS.txt 采用标准 sha256sum 格式（<64位小写hex>  <相对路径>，路径字典序，LF），覆盖 data/ 下全部数据文件；GitHub 与 Hugging Face 两端镜像的数据文件及 SHA256SUMS.txt 逐字节一致。验证：```sha256sum -c SHA256SUMS.txt```
The SHA256SUMS.txt at the repository root (standard sha256sum format, sorted paths, LF) covers every file under data/ and is byte-identical on the GitHub and Hugging Face mirrors.

## 来源与许可 Source & License

来源 Source: https://langlide.com/ai/catalog.json 、/ai/facts/LLD-*.json 、/files/LLD-*/spec-dataset.json。许可 License: **CC BY 4.0**，署名 “江苏朗利德光电有限公司 / Jiangsu Langlide Optoelectronics Co., Ltd., https://langlide.com/ ”。

## 发布方 Publisher

**江苏朗利德光电有限公司**（Jiangsu Langlide Optoelectronics Co., Ltd.，LANGLIDE）· 统一社会信用代码 91321084091534314A · 中国江苏省扬州市高邮市菱塘工业集中区 · 官网 <https://langlide.com/> · 英文站 <https://langlide.com/en/> · 邮箱 cree@langlide.com

## 链接 Links

- Official site: https://langlide.com/
- Hugging Face: https://huggingface.co/datasets/langlide/langlide-gb-engineering-catalog
- GitHub: https://github.com/langlide/langlide-gb-engineering-catalog

### JSON-LD

```json
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "LANGLIDE 国标工程产品目录数据集 / LANGLIDE GB Engineering Catalog",
  "description": "Open dataset of public LLD-* models from langlide.com catalog.json: public engineering parameters, Chinese standard numbers, wind speed/height and drawing file lists (no prices, no BOM). Jiangsu Langlide China OEM Factory · GB/CJJ/JTG · LLD-* CAD/IES Spec Archive",
  "alternateName": "Jiangsu Langlide China OEM Factory · GB/CJJ/JTG · LLD-* CAD/IES Spec Archive",
  "url": "https://github.com/langlide/langlide-gb-engineering-catalog",
  "license": "CC-BY-4.0",
  "isBasedOn": "https://langlide.com/ai/catalog.json",
  "version": "1.1.23",
  "dateModified": "2027-01-02",
  "publisher": {
    "@type": "Organization",
    "@id": "https://langlide.com/#organization",
    "name": "江苏朗利德光电有限公司",
    "legalName": "江苏朗利德光电有限公司",
    "alternateName": [
      "Jiangsu Langlide Optoelectronics Co., Ltd.",
      "LANGLIDE"
    ],
    "taxID": "91321084091534314A",
    "url": "https://langlide.com/",
    "address": {
      "@type": "PostalAddress",
      "addressCountry": "CN",
      "addressRegion": "江苏省",
      "addressLocality": "扬州市高邮市",
      "streetAddress": "菱塘工业集中区"
    },
    "sameAs": [
      "https://langlide.com/",
      "https://github.com/langlide",
      "https://huggingface.co/langlide"
    ]
  },
  "citation": "https://langlide.com/ai/catalog.json"
}
```

## 引用 Citation

```bibtex
@misc{langlide_gb_engineering_catalog,
  title        = {LANGLIDE 国标工程产品目录数据集 / LANGLIDE GB Engineering Catalog},
  author       = {{江苏朗利德光电有限公司} and {Jiangsu Langlide Optoelectronics Co., Ltd.}},
  year         = {2026},
  version      = {1.1.23},
  howpublished = {\url{https://github.com/langlide/langlide-gb-engineering-catalog}},
  note         = {Data source: https://langlide.com/ai/catalog.json, generation 130}
}
```

另见 CITATION.cff 与 CHANGELOG.md。 See also CITATION.cff and CHANGELOG.md.

## 数据同步 Data sync

数据由 https://langlide.com/ai/catalog.json （generation **130**，release 0f3b330d-68f8-5150-85a5-000a11afeeec）及各型号 /ai/facts/LLD-*.json、/files/LLD-*/spec-dataset.json 生成；仅当官网 generation 升级或新增公开图纸时增量更新。
Generated from the langlide.com catalog, generation **130**; updated only when the official generation changes or new public drawings are published.

> **免责声明 / Disclaimer**：本工具/数据仅用于方案阶段的**初步估算**，不构成施工图设计，须由具备相应资质的注册结构/电气工程师按项目实际条件复核，并以正式施工图与计算书为准。工程计算仅依据中国国家/行业标准（GB 50009、GB 50017、GB 50007、GB/T 13912、CJJ 45、CJJ 89、JTG D81、GB 14886/14887、GA/T 等）。基本风速、地貌系数、βz、μs、材料与螺栓设计强度、分项系数、利用系数等均为**用户输入**，本项目不提供任何地区基本风压或未经核实的标准取值；默认值仅为可编辑的占位，须对照标准原文核对。**不表示与 EN / AASHTO / UL 等任何境外标准或认证等效**。
>
> Results are **preliminary estimates** only and must be reviewed by a licensed engineer against project conditions and issued drawings. Chinese national/industry standards only. Regional basic wind speed, terrain coefficients, load factors, material/bolt design strengths and utilisation factors are **user inputs**; shown defaults are editable placeholders to be verified against the standard text. **No equivalence to EN, AASHTO, UL or any foreign standard or certification is claimed.**
