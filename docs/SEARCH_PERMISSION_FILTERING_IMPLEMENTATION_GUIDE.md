# Wiki.js 搜索权限过滤实现指南
# Search Permission Filtering Implementation Guide

## 中文版

### 1. 当前实现分析

#### 1.1 现状概述

Wiki.js **已经支持**基于用户组权限过滤搜索内容，但采用的是**后置过滤**（Post-Query Filtering）方式。

**实现位置**：`/server/graph/resolvers/page.js` 的 `search` 方法

```javascript
async search (obj, args, context) {
  if (WIKI.data.searchEngine) {
    const resp = await WIKI.data.searchEngine.query(args.query, args)
    return {
      ...resp,
      results: _.filter(resp.results, r => {
        return WIKI.auth.checkAccess(context.req.user, ['read:pages'], {
          path: r.path,
          locale: r.locale,
          tags: r.tags
        })
      })
    }
  }
}
```

#### 1.2 权限检查机制

权限检查通过 `WIKI.auth.checkAccess()` 实现，位于 `/server/core/auth.js`：

**检查层级**：
1. **系统管理员权限**：`manage:system` 拥有所有权限
2. **全局权限**：检查用户是否拥有所需的全局权限（如 `read:pages`）
3. **页面规则**：基于用户组的页面规则（pageRules）进行细粒度控制

**页面规则匹配类型**：
- `EXACT`：精确路径匹配（最高优先级）
- `TAG`：标签匹配
- `REGEX`：正则表达式匹配
- `END`：路径后缀匹配
- `START`：路径前缀匹配（最低优先级）

**页面规则支持**：
- 按路径过滤（支持多种匹配模式）
- 按语言区域过滤
- 按标签过滤
- 允许（allow）或拒绝（deny）规则

### 2. 当前实现的局限性

#### 2.1 主要问题

1. **性能问题**
   - 搜索引擎返回的结果中可能包含大量用户无权访问的页面
   - 过滤发生在获取结果之后，浪费网络和计算资源
   - 对于大型 Wiki，每次搜索都需要检查所有返回结果的权限

2. **结果准确性问题**
   - `totalHits` 计数包含了用户无法访问的页面
   - 分页不准确：请求 50 条结果，过滤后可能只剩 10 条
   - 用户可能看到"共 100 条结果"，但实际只能访问 20 条

3. **用户体验问题**
   - 分页导航不可靠
   - "没有更多结果"的判断不准确
   - 搜索建议可能包含无权访问的页面

#### 2.2 受影响的搜索引擎

所有搜索引擎都受此问题影响：
- **db** (默认数据库搜索)
- **elasticsearch** (6.x, 7.x, 8.x)
- **algolia**
- **aws** (Amazon CloudSearch)
- **azure** (Azure Cognitive Search)
- **manticore**
- **postgres** (PostgreSQL 全文搜索)
- **solr**
- **sphinx**

### 3. 推荐的实现方案

#### 3.1 架构设计原则

**混合方案**：结合前置过滤和后置过滤

1. **前置过滤**（Pre-Query Filtering）：在搜索引擎层面应用简单、可索引的权限条件
2. **后置过滤**（Post-Query Filtering）：对复杂的页面规则进行最终验证

#### 3.2 实现策略

##### 策略 A：基于索引的权限过滤（推荐用于外部搜索引擎）

**适用于**：Elasticsearch, Algolia, Azure, AWS CloudSearch, Solr

**核心思想**：在索引时存储权限信息，查询时应用权限过滤

**实现步骤**：

1. **扩展页面索引结构**

在索引时添加权限相关字段：

```javascript
// 索引文档结构
{
  id: 'page-hash',
  title: 'Page Title',
  content: 'Page content...',
  path: 'path/to/page',
  locale: 'en',
  tags: ['tag1', 'tag2'],
  
  // 新增权限字段
  isPublished: true,
  isPrivate: false,
  allowedGroups: [1, 2, 5],  // 允许访问的组 ID
  deniedGroups: [3],          // 明确拒绝的组 ID
  pathPrefix: 'path/to',      // 用于路径匹配
  requiresAuth: true          // 是否需要认证
}
```

2. **在索引时计算权限**

修改搜索引擎的 `created`, `updated` 方法：

```javascript
async function calculatePagePermissions(page) {
  const allowedGroups = []
  const deniedGroups = []
  
  // 获取所有组的页面规则
  const groups = await WIKI.models.groups.query()
  
  for (const group of groups) {
    for (const rule of group.pageRules) {
      if (matchesPageRule(page, rule)) {
        if (rule.deny) {
          deniedGroups.push(group.id)
        } else if (rule.roles.includes('read:pages')) {
          allowedGroups.push(group.id)
        }
      }
    }
  }
  
  return { allowedGroups, deniedGroups }
}
```

3. **在查询时应用过滤**

修改 `query` 方法添加权限过滤条件：

```javascript
async query(q, opts, user) {
  // 获取用户的组 ID
  const userGroups = user.groups.map(g => g.id)
  
  // 构建搜索查询（以 Elasticsearch 为例）
  const searchQuery = {
    bool: {
      must: [
        {
          simple_query_string: {
            query: `*${q}*`,
            fields: ['title^20', 'description^3', 'content']
          }
        }
      ],
      filter: [
        { term: { isPublished: true } },
        {
          bool: {
            should: [
              // 公开页面
              { term: { requiresAuth: false } },
              // 或者用户在允许的组中
              {
                bool: {
                  must: [
                    { terms: { allowedGroups: userGroups } },
                    {
                      bool: {
                        must_not: [
                          { terms: { deniedGroups: userGroups } }
                        ]
                      }
                    }
                  ]
                }
              }
            ]
          }
        }
      ]
    }
  }
  
  // 执行搜索...
}
```

##### 策略 B：数据库层面过滤（推荐用于 DB 和 Postgres 搜索）

**适用于**：db (默认搜索), postgres (PostgreSQL 全文搜索)

**实现步骤**：

1. **在数据库查询中添加权限 JOIN**

修改 `/server/modules/search/db/engine.js`：

```javascript
async query(q, opts, user) {
  const userGroups = user.groups.map(g => _.isObject(g) ? g.id : g)
  
  const results = await WIKI.models.pages.query()
    .column('pages.id', 'title', 'description', 'path', 'localeCode as locale')
    .withGraphJoined('tags')
    .modifyGraph('tags', builder => {
      builder.select('tag')
    })
    .where(builder => {
      builder.where('isPublished', true)
      
      // 添加权限过滤
      builder.andWhere(subBuilder => {
        // 如果用户是管理员
        if (user.permissions.includes('manage:system')) {
          return
        }
        
        // 应用页面规则
        applyPageRulesFilter(subBuilder, user, userGroups)
      })
      
      // 原有的搜索条件
      if (opts.locale) {
        builder.andWhere('localeCode', opts.locale)
      }
      if (opts.path) {
        builder.andWhere('path', 'like', `${opts.path}%`)
      }
      builder.andWhere(builderSub => {
        if (WIKI.config.db.type === 'postgres') {
          builderSub.where('title', 'ILIKE', `%${q}%`)
          builderSub.orWhere('description', 'ILIKE', `%${q}%`)
          builderSub.orWhere('path', 'ILIKE', `%${q.toLowerCase()}%`)
        } else {
          builderSub.where('title', 'LIKE', `%${q}%`)
          builderSub.orWhere('description', 'LIKE', `%${q}%`)
          builderSub.orWhere('path', 'LIKE', `%${q.toLowerCase()}%`)
        }
      })
    })
    .limit(WIKI.config.search.maxHits)
  
  return {
    results,
    suggestions: [],
    totalHits: results.length
  }
}

function applyPageRulesFilter(builder, user, userGroups) {
  // 这里需要将 WIKI.auth.checkAccess 中的逻辑转换为 SQL
  // 这是一个复杂的任务，因为页面规则支持多种匹配模式
  
  // 简化版本：只处理路径前缀匹配
  const allowedPaths = []
  const deniedPaths = []
  
  for (const groupId of userGroups) {
    const rules = WIKI.auth.groups[groupId]?.pageRules || []
    for (const rule of rules) {
      if (rule.match === 'START' && rule.roles.includes('read:pages')) {
        if (rule.deny) {
          deniedPaths.push(rule.path)
        } else {
          allowedPaths.push(rule.path)
        }
      }
    }
  }
  
  if (allowedPaths.length > 0) {
    builder.andWhere(subBuilder => {
      for (const path of allowedPaths) {
        subBuilder.orWhere('path', 'like', `${path}%`)
      }
    })
  }
  
  if (deniedPaths.length > 0) {
    for (const path of deniedPaths) {
      builder.andWhere('path', 'not like', `${path}%`)
    }
  }
}
```

#### 3.3 更新 GraphQL Resolver

修改 `/server/graph/resolvers/page.js`，传递用户信息：

```javascript
async search (obj, args, context) {
  if (WIKI.data.searchEngine) {
    // 将用户信息传递给搜索引擎
    const resp = await WIKI.data.searchEngine.query(
      args.query, 
      args, 
      context.req.user  // 新增参数
    )
    
    // 保留后置过滤作为额外的安全层
    // 特别是对于复杂的页面规则（REGEX, TAG, EXACT）
    return {
      ...resp,
      results: _.filter(resp.results, r => {
        return WIKI.auth.checkAccess(context.req.user, ['read:pages'], {
          path: r.path,
          locale: r.locale,
          tags: r.tags
        })
      })
    }
  } else {
    return {
      results: [],
      suggestions: [],
      totalHits: 0
    }
  }
}
```

### 4. 实现细节和注意事项

#### 4.1 性能优化

1. **缓存权限计算结果**
   - 用户的有效权限可以缓存一段时间
   - 页面的权限信息应在页面规则更新时重新计算

2. **批量更新索引**
   - 当组权限更改时，需要重新索引受影响的页面
   - 实现增量更新机制避免全量重建

3. **异步索引更新**
   - 权限变更后的索引更新可以异步进行
   - 在更新完成前，后置过滤提供正确的结果

#### 4.2 安全考虑

1. **纵深防御**
   - 即使实现了前置过滤，也要保留后置过滤
   - 前置过滤提高性能，后置过滤保证安全

2. **权限降级**
   - 如果索引中的权限信息不完整或过期
   - 后置过滤确保不会泄露未授权内容

3. **审计日志**
   - 记录权限拒绝事件
   - 监控异常的权限访问模式

#### 4.3 兼容性

1. **向后兼容**
   - 新增字段对现有索引是可选的
   - 如果权限字段不存在，回退到后置过滤

2. **搜索引擎差异**
   - 不同搜索引擎有不同的过滤能力
   - 为每个引擎提供适配的实现

#### 4.4 数据一致性

1. **权限变更传播**
```javascript
// 在 /server/models/groups.js 中添加钩子
class Group extends Model {
  async $afterUpdate() {
    // 当组权限更改时
    if (this.pageRules) {
      // 触发相关页面重新索引
      await WIKI.events.emit('groupPermissionsChanged', {
        groupId: this.id,
        pageRules: this.pageRules
      })
    }
  }
}

// 在搜索引擎中监听事件
WIKI.events.on('groupPermissionsChanged', async (data) => {
  // 找到受影响的页面
  const affectedPages = await findAffectedPages(data.pageRules)
  // 重新索引这些页面
  for (const page of affectedPages) {
    await WIKI.data.searchEngine.updated(page)
  }
})
```

### 5. 分阶段实现路线图

#### 阶段 1：基础架构（1-2 周）

- [ ] 设计权限索引字段结构
- [ ] 实现权限计算函数
- [ ] 添加单元测试
- [ ] 更新 GraphQL resolver 传递用户信息

#### 阶段 2：数据库搜索引擎（1 周）

- [ ] 实现 db 搜索引擎的权限过滤
- [ ] 实现 postgres 搜索引擎的权限过滤
- [ ] 测试和优化查询性能

#### 阶段 3：外部搜索引擎（2-3 周）

- [ ] 实现 Elasticsearch 的权限索引和查询
- [ ] 实现 Algolia 的权限过滤
- [ ] 实现其他搜索引擎（Azure, AWS, Solr 等）
- [ ] 为每个引擎添加集成测试

#### 阶段 4：权限变更处理（1-2 周）

- [ ] 实现组权限变更事件监听
- [ ] 实现增量索引更新
- [ ] 实现权限缓存机制
- [ ] 添加性能监控

#### 阶段 5：测试和优化（1-2 周）

- [ ] 端到端测试
- [ ] 性能基准测试
- [ ] 安全审计
- [ ] 文档编写

### 6. 测试策略

#### 6.1 单元测试

```javascript
describe('Search Permission Filtering', () => {
  it('should filter results based on user group', async () => {
    const user = {
      id: 1,
      groups: [{ id: 2, name: 'Editors' }],
      permissions: ['read:pages']
    }
    
    const results = await WIKI.data.searchEngine.query('test', {}, user)
    
    // 验证所有结果都是用户可访问的
    for (const result of results.results) {
      expect(
        WIKI.auth.checkAccess(user, ['read:pages'], {
          path: result.path,
          locale: result.locale
        })
      ).toBe(true)
    }
  })
  
  it('should respect deny rules', async () => {
    // 测试拒绝规则优先级
  })
  
  it('should handle complex page rules', async () => {
    // 测试 REGEX, TAG, EXACT 匹配
  })
})
```

#### 6.2 集成测试

```javascript
describe('Search Integration', () => {
  it('should return accurate totalHits', async () => {
    // 验证 totalHits 只包含可访问的页面
  })
  
  it('should support pagination correctly', async () => {
    // 验证分页功能
  })
  
  it('should update index on permission change', async () => {
    // 测试权限变更后的索引更新
  })
})
```

#### 6.3 性能测试

```javascript
describe('Performance', () => {
  it('should improve query performance', async () => {
    const start = Date.now()
    await WIKI.data.searchEngine.query('test', {}, user)
    const duration = Date.now() - start
    
    expect(duration).toBeLessThan(1000) // 应该在 1 秒内完成
  })
})
```

### 7. 示例代码

完整的 Elasticsearch 实现示例：

```javascript
// /server/modules/search/elasticsearch/engine.js

module.exports = {
  // ... 其他方法 ...
  
  /**
   * 计算页面的权限信息
   */
  async calculatePermissions(page) {
    const allowedGroups = []
    const deniedGroups = []
    
    const groups = await WIKI.models.groups.query()
    
    for (const group of groups) {
      const rules = group.pageRules || []
      
      for (const rule of rules) {
        if (!rule.roles.includes('read:pages')) continue
        
        let matches = false
        
        switch (rule.match) {
          case 'START':
            matches = page.path.startsWith(rule.path)
            break
          case 'END':
            matches = page.path.endsWith(rule.path)
            break
          case 'EXACT':
            matches = page.path === rule.path
            break
          case 'REGEX':
            matches = new RegExp(rule.path).test(page.path)
            break
          case 'TAG':
            matches = page.tags?.some(t => t.tag === rule.path)
            break
        }
        
        if (matches) {
          if (rule.deny) {
            deniedGroups.push(group.id)
          } else {
            allowedGroups.push(group.id)
          }
        }
      }
    }
    
    return {
      allowedGroups: _.uniq(allowedGroups),
      deniedGroups: _.uniq(deniedGroups),
      isPublic: allowedGroups.length === 0 && deniedGroups.length === 0
    }
  },
  
  /**
   * CREATE - 创建时包含权限信息
   */
  async created(page) {
    const permissions = await this.calculatePermissions(page)
    
    await this.client.index({
      index: this.config.indexName,
      id: page.hash,
      body: {
        suggest: this.buildSuggest(page),
        locale: page.localeCode,
        path: page.path,
        title: page.title,
        description: page.description,
        content: page.safeContent,
        tags: await this.buildTags(page.id),
        
        // 权限字段
        isPublished: page.isPublished,
        isPrivate: page.isPrivate,
        allowedGroups: permissions.allowedGroups,
        deniedGroups: permissions.deniedGroups,
        isPublic: permissions.isPublic
      },
      refresh: true
    })
  },
  
  /**
   * QUERY - 查询时应用权限过滤
   */
  async query(q, opts, user) {
    // 如果用户是系统管理员，不应用权限过滤
    const isAdmin = user?.permissions?.includes('manage:system')
    const userGroups = user?.groups?.map(g => _.isObject(g) ? g.id : g) || []
    
    const queryBody = {
      query: {
        bool: {
          must: [
            {
              simple_query_string: {
                query: `*${q}*`,
                fields: ['title^20', 'description^3', 'tags^8', 'content^1'],
                default_operator: 'and',
                analyze_wildcard: true
              }
            }
          ]
        }
      },
      from: 0,
      size: 50,
      _source: ['title', 'description', 'path', 'locale']
    }
    
    // 添加权限过滤（仅对非管理员）
    if (!isAdmin && userGroups.length > 0) {
      queryBody.query.bool.filter = [
        { term: { isPublished: true } },
        {
          bool: {
            should: [
              // 公开页面
              { term: { isPublic: true } },
              // 或用户在允许组中且不在拒绝组中
              {
                bool: {
                  must: [
                    { terms: { allowedGroups: userGroups } }
                  ],
                  must_not: [
                    { terms: { deniedGroups: userGroups } }
                  ]
                }
              }
            ],
            minimum_should_match: 1
          }
        }
      ]
    } else if (!isAdmin) {
      // 未登录用户只能看公开页面
      queryBody.query.bool.filter = [
        { term: { isPublished: true } },
        { term: { isPublic: true } }
      ]
    }
    
    try {
      const results = await this.client.search({
        index: this.config.indexName,
        body: queryBody
      })
      
      return {
        results: _.get(results, 'hits.hits', []).map(r => ({
          id: r._id,
          locale: r._source.locale,
          path: r._source.path,
          title: r._source.title,
          description: r._source.description
        })),
        suggestions: [],
        totalHits: _.get(results, 'hits.total.value', 0)
      }
    } catch (err) {
      WIKI.logger.warn('Search Engine Error: ', err)
      return {
        results: [],
        suggestions: [],
        totalHits: 0
      }
    }
  }
}
```

---

## English Version

### 1. Current Implementation Analysis

#### 1.1 Current Status

Wiki.js **already supports** filtering search content based on user group permissions, but it uses **Post-Query Filtering**.

**Implementation Location**: `search` method in `/server/graph/resolvers/page.js`

```javascript
async search (obj, args, context) {
  if (WIKI.data.searchEngine) {
    const resp = await WIKI.data.searchEngine.query(args.query, args)
    return {
      ...resp,
      results: _.filter(resp.results, r => {
        return WIKI.auth.checkAccess(context.req.user, ['read:pages'], {
          path: r.path,
          locale: r.locale,
          tags: r.tags
        })
      })
    }
  }
}
```

#### 1.2 Permission Check Mechanism

Permission checking is implemented through `WIKI.auth.checkAccess()` in `/server/core/auth.js`:

**Check Hierarchy**:
1. **System Admin Permission**: `manage:system` grants all permissions
2. **Global Permissions**: Checks if user has required global permissions (e.g., `read:pages`)
3. **Page Rules**: Fine-grained control based on user group page rules (pageRules)

**Page Rule Match Types**:
- `EXACT`: Exact path match (highest priority)
- `TAG`: Tag-based match
- `REGEX`: Regular expression match
- `END`: Path suffix match
- `START`: Path prefix match (lowest priority)

**Page Rule Features**:
- Path filtering (supports multiple match patterns)
- Locale filtering
- Tag filtering
- Allow or deny rules

### 2. Limitations of Current Implementation

#### 2.1 Main Issues

1. **Performance Issues**
   - Search engine may return many pages the user cannot access
   - Filtering occurs after retrieval, wasting network and compute resources
   - For large wikis, every search requires checking permissions for all returned results

2. **Result Accuracy Issues**
   - `totalHits` count includes pages the user cannot access
   - Pagination is inaccurate: requesting 50 results may yield only 10 after filtering
   - User may see "100 total results" but can only access 20

3. **User Experience Issues**
   - Unreliable pagination navigation
   - Inaccurate "no more results" indication
   - Search suggestions may include inaccessible pages

#### 2.2 Affected Search Engines

All search engines are affected:
- **db** (default database search)
- **elasticsearch** (6.x, 7.x, 8.x)
- **algolia**
- **aws** (Amazon CloudSearch)
- **azure** (Azure Cognitive Search)
- **manticore**
- **postgres** (PostgreSQL full-text search)
- **solr**
- **sphinx**

### 3. Recommended Implementation

#### 3.1 Architecture Design Principles

**Hybrid Approach**: Combine pre-query and post-query filtering

1. **Pre-Query Filtering**: Apply simple, indexable permission conditions at search engine level
2. **Post-Query Filtering**: Final validation for complex page rules

#### 3.2 Implementation Strategy

##### Strategy A: Index-Based Permission Filtering (Recommended for External Search Engines)

**Applicable to**: Elasticsearch, Algolia, Azure, AWS CloudSearch, Solr

**Core Idea**: Store permission information during indexing, apply permission filters during queries

**Implementation Steps**:

1. **Extend Page Index Structure**

Add permission-related fields during indexing:

```javascript
// Index document structure
{
  id: 'page-hash',
  title: 'Page Title',
  content: 'Page content...',
  path: 'path/to/page',
  locale: 'en',
  tags: ['tag1', 'tag2'],
  
  // New permission fields
  isPublished: true,
  isPrivate: false,
  allowedGroups: [1, 2, 5],  // Group IDs allowed to access
  deniedGroups: [3],          // Explicitly denied group IDs
  pathPrefix: 'path/to',      // For path matching
  requiresAuth: true          // Requires authentication
}
```

2. **Calculate Permissions During Indexing**

Modify search engine `created`, `updated` methods to calculate permissions.

3. **Apply Filters During Query**

Modify `query` method to add permission filter conditions.

##### Strategy B: Database-Level Filtering (Recommended for DB and Postgres Search)

**Applicable to**: db (default search), postgres (PostgreSQL full-text search)

Modify database queries to include permission JOINs and filters.

### 4. Implementation Details and Considerations

#### 4.1 Performance Optimization

1. **Cache Permission Calculations**
2. **Batch Index Updates**
3. **Async Index Updates**

#### 4.2 Security Considerations

1. **Defense in Depth** - retain post-query filtering
2. **Permission Degradation** - fallback mechanisms
3. **Audit Logging**

### 5. Phased Implementation Roadmap

#### Phase 1: Foundation (1-2 weeks)
#### Phase 2: Database Search Engines (1 week)
#### Phase 3: External Search Engines (2-3 weeks)
#### Phase 4: Permission Change Handling (1-2 weeks)
#### Phase 5: Testing and Optimization (1-2 weeks)

### 6. Conclusion

The current implementation provides functional permission filtering but has significant performance and accuracy limitations. The recommended hybrid approach combines the efficiency of pre-query filtering with the security of post-query validation.

**Key Takeaways**:
- **Current implementation**: Post-query filtering only (works but inefficient)
- **Problem**: Performance issues and pagination inaccuracies
- **Solution**: Hybrid pre-query + post-query filtering
- **Priority**: Implement for database engines first, then external engines
- **Timeline**: 6-10 weeks for complete implementation
- **Security**: Always maintain post-query filtering as a safety net

**Recommendation**: Start with the database search engines (db, postgres) as they are simpler to implement and most commonly used, then gradually extend to external search engines based on user requirements.
