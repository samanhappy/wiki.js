# Wiki.js 搜索权限过滤分析与实现指南

## 问题分析 / Problem Analysis

### 中文

**问题**: 分析当前实现，搜索时，是否可以根据不同用户组的权限来过滤内容

**回答**: Wiki.js 当前**已经支持**根据用户组权限过滤搜索内容，但实现方式存在局限性。

#### 当前实现方式

- **实现位置**: `/server/graph/resolvers/page.js` 中的 `search` 方法
- **过滤方式**: **后置过滤** (Post-Query Filtering)
- **工作原理**: 
  1. 搜索引擎先返回所有匹配的结果
  2. GraphQL resolver 使用 `WIKI.auth.checkAccess()` 逐一检查每个结果的权限
  3. 过滤掉用户无权访问的页面后返回给客户端

#### 主要局限性

1. **性能问题**: 搜索引擎返回大量用户无权访问的页面，浪费资源
2. **分页不准确**: 请求 50 条结果可能过滤后只剩 10 条
3. **计数不准确**: `totalHits` 包含用户无法访问的页面数量
4. **用户体验差**: 分页导航不可靠，"没有更多结果"判断不准确

#### 支持的权限功能

Wiki.js 的权限系统非常强大，支持：

- ✅ 全局权限检查 (`read:pages`, `write:pages` 等)
- ✅ 基于路径的页面规则（前缀、后缀、精确、正则表达式匹配）
- ✅ 基于标签的页面规则
- ✅ 基于语言区域的页面规则
- ✅ 允许/拒绝规则
- ✅ 规则优先级和特异性计算

### English

**Question**: Analyze the current implementation, when searching, can content be filtered based on different user group permissions?

**Answer**: Wiki.js **currently supports** filtering search content based on user group permissions, but the implementation has limitations.

#### Current Implementation

- **Location**: `search` method in `/server/graph/resolvers/page.js`
- **Filtering Method**: **Post-Query Filtering**
- **How it works**: 
  1. Search engine returns all matching results first
  2. GraphQL resolver checks permissions for each result using `WIKI.auth.checkAccess()`
  3. Filters out inaccessible pages and returns to client

#### Main Limitations

1. **Performance**: Search engine returns many inaccessible pages, wasting resources
2. **Inaccurate Pagination**: Requesting 50 results may yield only 10 after filtering
3. **Inaccurate Count**: `totalHits` includes pages user cannot access
4. **Poor UX**: Unreliable pagination navigation, inaccurate "no more results" indication

#### Supported Permission Features

Wiki.js has a powerful permission system supporting:

- ✅ Global permission checks (`read:pages`, `write:pages`, etc.)
- ✅ Path-based page rules (prefix, suffix, exact, regex matching)
- ✅ Tag-based page rules
- ✅ Locale-based page rules
- ✅ Allow/deny rules
- ✅ Rule priority and specificity calculation

---

## 实现指南 / Implementation Guide

详细的实现指南请查看：**[SEARCH_PERMISSION_FILTERING_IMPLEMENTATION_GUIDE.md](./SEARCH_PERMISSION_FILTERING_IMPLEMENTATION_GUIDE.md)**

该文档包含：

### 中文内容

1. **当前实现详细分析**
   - 权限检查机制详解
   - 页面规则匹配类型
   - 现有代码位置和工作原理

2. **局限性分析**
   - 性能问题详解
   - 结果准确性问题
   - 用户体验影响
   - 受影响的搜索引擎列表

3. **推荐实现方案**
   - 策略 A: 基于索引的权限过滤（适用于 Elasticsearch, Algolia 等）
   - 策略 B: 数据库层面过滤（适用于 DB, Postgres 搜索）
   - 混合方案设计原则

4. **完整实现示例**
   - Elasticsearch 完整代码示例
   - 权限计算函数实现
   - 查询时权限过滤逻辑
   - GraphQL Resolver 更新

5. **实现细节**
   - 性能优化策略
   - 安全考虑
   - 兼容性处理
   - 数据一致性保证

6. **分阶段实施路线图**
   - 5 个阶段的详细计划
   - 每个阶段的任务清单
   - 预计时间安排（6-10 周）

7. **测试策略**
   - 单元测试示例
   - 集成测试示例
   - 性能测试示例

### English Content

1. **Detailed Current Implementation Analysis**
2. **Limitations Analysis**
3. **Recommended Implementation**
4. **Complete Implementation Examples**
5. **Implementation Details**
6. **Phased Implementation Roadmap**
7. **Testing Strategy**

---

## 快速结论 / Quick Summary

### 中文

**是否支持根据用户组权限过滤搜索？**

✅ **支持** - 但只在后端 GraphQL resolver 层面实现，存在性能和准确性问题。

**推荐方案：**

实现混合过滤策略：
1. **前置过滤**（搜索引擎层面）：提高性能和准确性
2. **后置过滤**（GraphQL 层面）：保证安全性（现有实现）

**实施优先级：**

1. 先实现数据库搜索引擎（db, postgres）- 使用最广泛，实现较简单
2. 再实现外部搜索引擎（Elasticsearch, Algolia 等）- 需要更多工作

**预计工作量：** 6-10 周

### English

**Does it support filtering search based on user group permissions?**

✅ **Yes** - But only implemented at the backend GraphQL resolver layer, with performance and accuracy issues.

**Recommended Solution:**

Implement hybrid filtering strategy:
1. **Pre-Query Filtering** (search engine level): Improve performance and accuracy
2. **Post-Query Filtering** (GraphQL level): Ensure security (existing implementation)

**Implementation Priority:**

1. Database search engines first (db, postgres) - Most widely used, simpler to implement
2. External search engines next (Elasticsearch, Algolia, etc.) - Requires more work

**Estimated Effort:** 6-10 weeks

---

## 文件列表 / File List

- **[SEARCH_PERMISSION_FILTERING_IMPLEMENTATION_GUIDE.md](./SEARCH_PERMISSION_FILTERING_IMPLEMENTATION_GUIDE.md)** - 完整实现指南（874 行，包含中英文双语版本）/ Complete implementation guide (874 lines, bilingual Chinese/English)

---

## 相关代码位置 / Related Code Locations

### 权限检查 / Permission Checking
- `/server/core/auth.js` - `checkAccess()` 方法
- `/server/models/groups.js` - 用户组模型和页面规则

### 搜索实现 / Search Implementation
- `/server/graph/resolvers/page.js` - `search` resolver（当前后置过滤位置）
- `/server/models/searchEngines.js` - 搜索引擎管理
- `/server/modules/search/*/engine.js` - 各个搜索引擎实现

### 搜索引擎 / Search Engines
- `/server/modules/search/db/engine.js` - 数据库搜索（默认）
- `/server/modules/search/elasticsearch/engine.js` - Elasticsearch
- `/server/modules/search/algolia/engine.js` - Algolia
- `/server/modules/search/postgres/engine.js` - PostgreSQL 全文搜索
- 其他搜索引擎...

---

## 下一步行动 / Next Steps

### 如果要实现前置过滤 / If Implementing Pre-Query Filtering

1. 阅读完整实现指南
2. 评估当前使用的搜索引擎
3. 根据路线图开始实施
4. 从数据库搜索引擎开始
5. 添加测试和性能监控
6. 逐步扩展到其他搜索引擎

### 如果维持现状 / If Maintaining Current Status

当前实现已经功能完整，只是有性能和准确性的权衡。对于中小型 Wiki，现有方案可能已经足够。

The current implementation is functionally complete, just with performance and accuracy trade-offs. For small to medium wikis, the existing solution may be sufficient.

---

**创建日期 / Created**: 2025-12-09  
**作者 / Author**: GitHub Copilot (via analysis request)  
**状态 / Status**: ✅ 分析完成，实现指南已提供 / Analysis complete, implementation guide provided
