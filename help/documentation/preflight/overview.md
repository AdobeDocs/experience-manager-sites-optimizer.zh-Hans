---
title: AEM Sites Optimizer Preflight
description: 了解Preflight及其运行的审核，以便在发布之前评估您的页面。
TQID: https://experienceleague.adobe.com/pZrPXBAaroTlpEsfSluFiLW2Noy4y5sD4dZHTsXgSfA
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: d6cc75602d87ab6dd48ec623ba85b8f0cfe7da2a
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 48%
---
# AEM Sites Optimizer Preflight

![预检结果仪表板](./assets/overview/hero.png){align="center"}

>[!NOTE]
>
>从[AEM 2026.7.0 （发行版27083）](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/release-notes/maintenance/2026/2026-7-0#release-27083)开始，Preflight内置到AEM Sites页面编辑器工具栏中。 有关详细信息，请参阅[预检设置](./setup.md)。

AEM Sites Optimizer中的Preflight可帮助您在页面上线之前验证和优化页面，方法是分析内容和结构并展示包含可操作推荐的商机。 它经过专门设计，面向希望能确保页面高质量、高性能、发布准备就绪、同时减少返工的作者、营销人员和开发人员。

您可以从创作环境中启动Preflight，然后选择&#x200B;**分析页面**&#x200B;以运行其审核。 审核会评估页面的一个方面，如元数据、标题结构或颜色对比度，并将与审核相关的预检分组为多个类别，如&#x200B;**SEO**&#x200B;和&#x200B;**辅助功能**。 然后，Preflight会报告审核通过页面的百分比，以及它找到的机会 — 您可以改进的具体内容，每个内容都有一个切实可行的建议。

## 开始使用 Preflight

开始使用 Preflight 非常简单。 设置Preflight，在创作环境中打开它，在您的页面上运行审核，然后Preflight完成其余操作。

1. [设置 Preflight](./setup.md)——了解如何为您的 AEM 实例设置 Preflight
1. [访问 Preflight](./access-preflight.md)——了解 Preflight 在创作环境中显示在哪里
1. [运行审核](./audits.md)——了解如何启动 Preflight 审核
1. [审核结果和机会](./audit-results.md)——了解如何解读审核结果

## 印前检查审计类别

<!--
CARDS

* ./opportunities/accessibility.md
* ./opportunities/seo.md
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight Accessibility Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/accessibility.md" title="印前检查辅助功能审核" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/accessibility/hero.png" alt="印前检查辅助功能审核"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" title="印前检查辅助功能审核">印前检查辅助功能审核</a>
                    </p>
                    <p class="is-size-6">了解Sites Optimizer中的Preflight辅助功能审核。</p>
                </div>
                <a href="./opportunities/accessibility.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">了解详情</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Preflight SEO Audits">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="./opportunities/seo.md" title="印前检查SEO审核" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="opportunities/assets/seo/hero.png" alt="印前检查SEO审核"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="./opportunities/seo.md" target="_blank" rel="referrer" title="印前检查SEO审核">预检SEO审核</a>
                    </p>
                    <p class="is-size-6">了解Sites Optimizer中的Preflight SEO审核。</p>
                </div>
                <a href="./opportunities/seo.md" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">了解详情</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->
