# FAQ

## 这个仓库如何被 Backstage 识别？

Backstage 会读取 `catalog-info.yaml` 中的组件定义，并根据 `annotations` 或 `location` 查找文档源。

## 为什么需要 `mkdocs.yml`？

`mkdocs.yml` 是 TechDocs 生成文档站点所需的配置文件，Backstage TechDocs 使用它来构建页面导航和主题。
