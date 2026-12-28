<div align="center">

# BetterWorld1998 · Unity 工具作品集

**把重复、易错的资源流程，做成可靠、可验证的编辑器工具。**

Unity Editor · C# · UI Toolkit · Asset Pipeline

![Unity](https://img.shields.io/badge/Unity-2021.3%2B%20%7C%206000.3.22f1-0b0b0b?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Editor%20Tools-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![UI Toolkit](https://img.shields.io/badge/UI-UI%20Toolkit-2ea44f?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-3da639?style=flat-square)

</div>

---

## 关于作品集

这里收录我独立设计、实现、测试并发布的 **Unity Editor 插件**。两个项目都面向资源管线：把重复、易错、难以追踪的环节，做成**可预览、可编辑、可验证**的生产力工具。

两个插件均以 **Unity 2021.3+** 为最低版本，在 **Unity 6000.3.22f1 / Windows** 上完成实机验证，同时提供 **UPM 包** 与 **`.unitypackage`** 两种安装方式。

## 项目一览

| 项目 | 简介 | 技术关键词 | 版本 |
| :--- | :--- | :--- | :---: |
| **[Asset Janitor](https://github.com/BetterWorld1998/AssetJanitor)** | Unity 冗余资源查询：未引用分析、引用追踪、重复内容检测 | `Unity Editor` `C#` `UI Toolkit` `Addressables` `SHA-256` | [v1.0.1](https://github.com/BetterWorld1998/AssetJanitor/releases/tag/v1.0.1) |
| **[Import Pilot](https://github.com/BetterWorld1998/ImportPilot)** | 按规则自动统一贴图、音频和 3D 模型的导入预设 | `Unity Editor` `C#` `UI Toolkit` `AssetPostprocessor` `规则引擎` | [v1.0.2](https://github.com/BetterWorld1998/ImportPilot/releases/tag/v1.0.2) |

---

## Asset Janitor · Unity 冗余资源查询

[![GitHub Repository](https://img.shields.io/badge/GitHub-BetterWorld1998%2FAssetJanitor-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/BetterWorld1998/AssetJanitor)
[![Latest Release](https://img.shields.io/badge/Release-v1.0.1-2ea44f?style=flat-square)](https://github.com/BetterWorld1998/AssetJanitor/releases/tag/v1.0.1)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://github.com/BetterWorld1998/AssetJanitor/blob/main/LICENSE.md)

> **一个只读的 Unity Editor 工具：找出可能冗余的资源，追踪引用链，解释“为什么被标记”，并导出筛选后的 CSV 报告。**

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/BetterWorld1998/AssetJanitor">
        <img src="assets/asset-janitor-overview.png" alt="Asset Janitor：未引用资源列表、统计摘要与选中资源的判定说明" width="100%">
      </a>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/BetterWorld1998/AssetJanitor">
        <img src="assets/asset-janitor-duplicates.png" alt="Asset Janitor：按 SHA-256 分组的重复贴图及建议保留成员" width="100%">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>未引用资源 · 引用来源与判定理由</sub></td>
    <td align="center"><sub>重复资源 · SHA-256 分组与保留建议</sub></td>
  </tr>
</table>

### 核心能力

- **引用可达性分析**：从场景、预制体等资源追踪引用关系，支持常用运行时保护目录、Addressables，以及针对 `AssetReference` GUID 的序列化文本补扫。
- **直接未引用 / 连带未引用**：区分直接无人引用的资源，以及只被未引用资源引用的“连带未引用”；在详情面板给出引用来源和判定原因。
- **重复内容识别**：按 SHA-256 对字节一致的资源分组，展示可节省空间、成员数量和建议保留的成员。
- **可控的误差边界**：保护目录、Addressables、GUID 补扫、查重、自定义保护正则均可开关或编辑；项目变更后明确标记结果已过期。
- **可操作的只读结果**：搜索、按类型 / 体积 / 引用方式筛选与排序，在 Project 中定位、复制路径，并导出当前可见行的 CSV；不会修改或删除项目资源。

### 验证

核心检查 **13 / 13**、UI Toolkit 回归 **9 / 9**；`.unitypackage` 在全新验证工程中导入并通过 API 冒烟测试。

[**查看源码与完整文档 →**](https://github.com/BetterWorld1998/AssetJanitor) · [**下载 v1.0.1 →**](https://github.com/BetterWorld1998/AssetJanitor/releases/tag/v1.0.1)

---

## Import Pilot · Unity 资源导入自动预设

[![GitHub Repository](https://img.shields.io/badge/GitHub-BetterWorld1998%2FImportPilot-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/BetterWorld1998/ImportPilot)
[![Latest Release](https://img.shields.io/badge/Release-v1.0.2-2ea44f?style=flat-square)](https://github.com/BetterWorld1998/ImportPilot/releases/tag/v1.0.2)
[![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)](https://github.com/BetterWorld1998/ImportPilot/blob/main/LICENSE.md)

> **一个由规则驱动的导入预设工具：按资源类型、路径 glob 与文件名前后缀匹配规则，在导入前统一写入 Texture / Audio / Model Importer 参数。**

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/BetterWorld1998/ImportPilot">
        <img src="assets/import-pilot-overview.png" alt="Import Pilot：命中规则的资源和已同步状态，右侧逐项对比当前与目标导入参数" width="100%">
      </a>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/BetterWorld1998/ImportPilot">
        <img src="assets/import-pilot-conflict.png" alt="Import Pilot：规则管理界面提示规则遮蔽冲突并阻止保存" width="100%">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center"><sub>导入预设清单 · 同步状态与逐项差异</sub></td>
    <td align="center"><sub>规则管理 · 遮蔽冲突实时提示与保存拦截</sub></td>
  </tr>
</table>

### 核心能力

- **规则驱动的导入预设**：按资源类型（贴图 / 音频 / 3D 模型）、路径 glob、文件名前缀和后缀匹配；规则自上而下首条命中，未命中的资源保持原样。
- **覆盖贴图、音频与模型参数**：贴图提供 13 个可配置的 Importer 参数（Texture Type、Sprite Mode、最大尺寸、压缩、Mipmap、Alpha 透明、Read/Write、过滤模式、Wrap Mode 等），并内置音乐、音效和模型的默认预设。
- **先预览、再应用**：扫描对比当前值与规则目标值，支持手动“全部应用”；也可开启“导入时自动应用”，由 `OnPreprocessAsset` 在资源导入前直接写入参数并触发重导复检。
- **可视化规则管理**：支持新建、启用 / 禁用、排序和删除规则；“覆盖”开关决定是否写入某参数，直接编辑未覆盖控件也会自动纳入规则并更新计数。
- **规则遮蔽保护**：检测被前一条规则完全遮蔽、永不生效的后一条启用规则；编辑时实时提示，保存时汇总并阻止写盘，调整规则或顺序后即可保存。

### 验证

核心检查 **16 / 16**、UI Toolkit 回归 **17 / 17**；`.unitypackage` 在全新验证工程中导入并通过 API 冒烟测试。

[**查看源码与完整文档 →**](https://github.com/BetterWorld1998/ImportPilot) · [**下载 v1.0.2 →**](https://github.com/BetterWorld1998/ImportPilot/releases/tag/v1.0.2)

---

## 工程与验证

- **自动化回归**：Asset Janitor 13 项核心 + 9 项 UI；Import Pilot 16 项核心 + 17 项 UI，全部通过。
- **真实环境冒烟**：两个 `.unitypackage` 均在独立的 Unity 6000.3.22f1 工程中重新导入，并通过 API 检查。
- **完整交付**：每个仓库包含 README、CHANGELOG、设计文档、测试脚本与界面截图；每个 GitHub Release 附带 UPM zip、`.unitypackage`、安装说明和 SHA-256 校验文件。

## 快速安装

在 Unity 的 **Package Manager** 中选择 **Add package from git URL…**：

```text
https://github.com/BetterWorld1998/AssetJanitor.git#v1.0.1
https://github.com/BetterWorld1998/ImportPilot.git#v1.0.2
```

也可以从各仓库的 **Releases** 下载 zip 后选择 `package.json` 本地安装，或直接导入 `.unitypackage`。详细步骤、兼容范围与设计说明见对应仓库的 README。

---

<div align="center">
<sub>Unity Editor Tools · Designed, built and verified by BetterWorld1998</sub>
</div>
