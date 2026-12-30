# 16Type Personality Framework & Web Architecture Guide

[![Website](https://img.shields.io/badge/Website-16type.cn-6366f1)](https://www.16type.cn)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE.md)

16 型人格（MBTI）理论框架、荣格八维认知功能参考指南，以及静态测评网站的前端架构实践笔记。

> 🌐 **在线体验与完整测评**：[https://www.16type.cn](https://www.16type.cn)

---

## 📖 项目简介

本仓库整理了 16 型人格模型的基础理论结构与认知功能对照表，同时附带一套基于 Next.js 纯静态导出的高性能内容站架构笔记，适合心理学爱好者、产品设计师与前端开发者参考。

### 目录结构

```text
.
├── README.md                          # 项目总览与 16 型人格速查
├── LICENSE                            # MIT 开源协议
├── .gitignore
└── docs/
    ├── dimensions-and-functions.md    # 四大维度与荣格八维认知功能详解
    └── architecture-notes.md          # Next.js 静态内容站架构与 SEO 实践
```

---

## 🧩 16 型人格速查（四大气质群组）

| 气质群组 | 核心特征 | 包含类型 |
| :--- | :--- | :--- |
| **分析家 (Analysts)** | 理性、战略思维、追求系统与逻辑 | `INTJ` · `INTP` · `ENTJ` · `ENTP` |
| **外交家 (Diplomats)** | 共情、理想主义、关注意义与人际连结 | `INFJ` · `INFP` · `ENFJ` · `ENFP` |
| **守护者 (Sentinels)** | 务实、责任感、重视秩序与稳定 | `ISTJ` · `ISFJ` · `ESTJ` · `ESFJ` |
| **探险家 (Explorers)** | 灵活、行动派、适应力强与体验导向 | `ISTP` · `ISFP` · `ESTP` · `ESFP` |

更多关于四大偏好维度（E/I、S/N、T/F、J/P）与荣格八维功能栈（Cognitive Function Stack）的详细对照，请参阅：[docs/dimensions-and-functions.md](./docs/dimensions-and-functions)。

---

## 🛠️ 静态网站架构参考

如果你正在构建偏内容、测评或知识库类型的静态网站，可以参考我们在架构设计中的核心实践：

- **纯静态导出**：基于 Next.js App Router + `output: 'export'`，零服务端运行时依赖，可部署至任意 CDN / 静态托管平台。
- **字体与性能**：使用 `next/font` 本地托管字体资源，配合基于 `IntersectionObserver` 的轻量渐入动效。
- **SEO 基础结构**：语义化 HTML、规范的 Meta / Open Graph 信息、静态 Sitemap 与清晰的 URL 层级。

详细技术笔记请参阅：[docs/architecture-notes.md](./docs/architecture-notes)。

---

## 🔗 相关链接

- **16型人格中文测评与深度解析**：[https://www.16type.cn](https://www.16type.cn)

## 📄 License

本项目文档与参考资料基于 [MIT License](./LICENSE.md) 开源。
