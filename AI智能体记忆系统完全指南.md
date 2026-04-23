# 🧠 AI智能体记忆系统完全指南

> [!tip] 核心观点
> 智能体的记忆系统不仅仅是存储对话历史，而是要让AI能够理解、检索和应用过去的经验。

---

## 📊 记忆系统架构

### 四层记忆模型

```
┌─────────────────────────────────────┐
│      感知层 (Perception Layer)       │  ← 输入处理
│  - 文本、图像、音频、结构化数据        │
└─────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│     工作记忆 (Working Memory)        │  ← 当前上下文
│  - 会话状态、当前任务、临时数据        │
└─────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│     短期记忆 (Short-term Memory)     │  ← 最近交互
│  - 对话历史、最近操作、缓存数据        │
└─────────────────────────────────────┘
                 ↓
┌─────────────────────────────────────┐
│     长期记忆 (Long-term Memory)      │  ← 持久知识
│  - 用户偏好、知识库、历史记录          │
└─────────────────────────────────────┘
```

---

## 🎯 1. 工作记忆 (Working Memory)

### 定义
当前正在使用的、活跃的信息，类似于人类的"当前思维"。

### 实现

```typescript
interface WorkingMemory {
  // 当前会话上下文
  sessionId: string;
  currentTask: string;
  activeContext: any;
  
  // 临时变量
  variables: Map<string, any>;
  
  // 当前状态
  state: {
    intent: string;          // 用户意图
    entities: Entity[];      // 识别的实体
    sentiment: string;       // 情感状态
    confidence: number;      // 置信度
  };
  
  // 时间戳
  lastUpdate: number;
}
```

### 代码实现

```typescript
class WorkingMemoryManager {
  private memory: WorkingMemory;
  private maxAge: number = 5 * 60 * 1000; // 5分钟

  constructor(sessionId: string) {
    this.memory = {
      sessionId,
      currentTask: '',
      activeContext: {},
      variables: new Map(),
      state: {
        intent: '',
        entities: [],
        sentiment: 'neutral',
        confidence: 0,
      },
      lastUpdate: Date.now(),
    };
  }

  // 更新工作记忆
  update(updates: Partial<WorkingMemory>) {
    this.memory = {
      ...this.memory,
      ...updates,
      lastUpdate: Date.now(),
    };
  }

  // 设置变量
  setVariable(key: string, value: any) {
    this.memory.variables.set(key, value);
  }

  // 获取变量
  getVariable(key: string): any {
    return this.memory.variables.get(key);
  }

  // 清理过期数据
  cleanup() {
    const now = Date.now();
    if (now - this.memory.lastUpdate > this.maxAge) {
      this.memory.variables.clear();
      this.memory.state = {
        intent: '',
        entities: [],
        sentiment: 'neutral',
        confidence: 0,
      };
    }
  }
}
```

---

## 💾 2. 短期记忆 (Short-term Memory)

### 定义
最近的对话历史和交互记录，通常保留几小时到几天。

### 实现

```typescript
interface ShortTermMemory {
  // 对话历史
  conversations: Conversation[];
  
  // 最近操作
  recentActions: Action[];
  
  // 缓存数据
  cache: Map<string, CacheEntry>;
  
  // 配置
  config: {
    maxConversations: number;  // 最大对话数
    maxActions: number;        // 最大操作数
    ttl: number;              // 过期时间
  };
}

interface Conversation {
  id: string;
  messages: Message[];
  startTime: number;
  endTime: number;
  summary?: string;  // 对话摘要
  metadata: any;
}

interface Message {
  role: 'user' | 'assistant' | 'system';
  content: string;
  timestamp: number;
  tokens: number;
  embedding?: number[];  // 向量嵌入
}

interface Action {
  type: string;
  description: string;
  timestamp: number;
  result: any;
}
```

### 代码实现

```typescript
class ShortTermMemoryManager {
  private memory: ShortTermMemory;

  constructor() {
    this.memory = {
      conversations: [],
      recentActions: [],
      cache: new Map(),
      config: {
        maxConversations: 10,
        maxActions: 100,
        ttl: 24 * 60 * 60 * 1000, // 24小时
      },
    };
  }

  // 添加对话
  addConversation(conversation: Conversation) {
    this.memory.conversations.unshift(conversation);
    
    // 限制数量
    if (this.memory.conversations.length > this.memory.config.maxConversations) {
      this.memory.conversations = this.memory.conversations.slice(
        0,
        this.memory.config.maxConversations
      );
    }
  }

  // 添加消息到当前对话
  addMessage(message: Message) {
    const currentConversation = this.memory.conversations[0];
    if (currentConversation) {
      currentConversation.messages.push(message);
    }
  }

  // 获取最近的对话历史
  getRecentHistory(limit: number = 10): Message[] {
    const messages: Message[] = [];
    
    for (const conv of this.memory.conversations) {
      messages.push(...conv.messages);
      if (messages.length >= limit) break;
    }
    
    return messages.slice(0, limit);
  }

  // 添加操作记录
  addAction(action: Action) {
    this.memory.recentActions.unshift(action);
    
    if (this.memory.recentActions.length > this.memory.config.maxActions) {
      this.memory.recentActions.pop();
    }
  }

  // 清理过期数据
  cleanup() {
    const now = Date.now();
    
    // 清理过期对话
    this.memory.conversations = this.memory.conversations.filter(
      conv => now - conv.startTime < this.memory.config.ttl
    );
    
    // 清理过期操作
    this.memory.recentActions = this.memory.recentActions.filter(
      action => now - action.timestamp < this.memory.config.ttl
    );
    
    // 清理过期缓存
    for (const [key, entry] of this.memory.cache.entries()) {
      if (now - entry.timestamp > this.memory.config.ttl) {
        this.memory.cache.delete(key);
      }
    }
  }
}
```

---

## 🗄️ 3. 长期记忆 (Long-term Memory)

### 定义
持久化的知识和经验，包括用户偏好、学习到的知识、历史模式等。

### 实现

```typescript
interface LongTermMemory {
  // 用户画像
  userProfile: UserProfile;
  
  // 知识库
  knowledgeBase: KnowledgeBase;
  
  // 历史模式
  patterns: Pattern[];
  
  // 向量数据库
  vectorStore: VectorStore;
  
  // 配置
  config: {
    persistence: boolean;
    sync: boolean;
    encryption: boolean;
  };
}

interface UserProfile {
  id: string;
  preferences: {
    language: string;
    style: string;
    topics: string[];
    goals: string[];
  };
  behavior: {
    activeHours: number[];
    commonQueries: string[];
    feedbackHistory: Feedback[];
  };
  relationships: {
    frequentlyMentioned: string[];
    importantDates: Date[];
  };
}

interface KnowledgeBase {
  documents: Document[];
  entities: Entity[];
  relations: Relation[];
  facts: Fact[];
}

interface Pattern {
  id: string;
  type: string;
  description: string;
  examples: string[];
  confidence: number;
  lastUsed: number;
  usageCount: number;
}
```

### 代码实现

```typescript
class LongTermMemoryManager {
  private memory: LongTermMemory;
  private storage: StorageService;
  private vectorDB: VectorDatabase;

  constructor() {
    this.memory = {
      userProfile: this.initUserProfile(),
      knowledgeBase: {
        documents: [],
        entities: [],
        relations: [],
        facts: [],
      },
      patterns: [],
      vectorStore: new VectorStore(),
      config: {
        persistence: true,
        sync: false,
        encryption: true,
      },
    };
    
    this.storage = new StorageService();
    this.vectorDB = new VectorDatabase();
  }

  // 保存用户偏好
  async saveUserPreference(key: string, value: any) {
    this.memory.userProfile.preferences[key] = value;
    await this.storage.save('userProfile', this.memory.userProfile);
  }

  // 添加知识
  async addKnowledge(document: Document) {
    // 1. 生成向量嵌入
    const embedding = await this.vectorDB.embed(document.content);
    
    // 2. 存储到向量数据库
    await this.vectorDB.insert({
      id: document.id,
      content: document.content,
      embedding,
      metadata: document.metadata,
    });
    
    // 3. 添加到知识库
    this.memory.knowledgeBase.documents.push(document);
    
    // 4. 持久化
    await this.storage.save('knowledgeBase', this.memory.knowledgeBase);
  }

  // 检索相关记忆
  async retrieveRelevantMemories(query: string, limit: number = 5) {
    // 1. 生成查询向量
    const queryEmbedding = await this.vectorDB.embed(query);
    
    // 2. 向量搜索
    const results = await this.vectorDB.search(queryEmbedding, limit);
    
    // 3. 返回最相关的记忆
    return results.map(result => ({
      content: result.content,
      score: result.score,
      metadata: result.metadata,
    }));
  }

  // 学习模式
  async learnPattern(pattern: Pattern) {
    const existing = this.memory.patterns.find(p => p.type === pattern.type);
    
    if (existing) {
      // 更新现有模式
      existing.examples.push(...pattern.examples);
      existing.confidence = Math.min(existing.confidence + 0.1, 1.0);
      existing.usageCount++;
    } else {
      // 添加新模式
      this.memory.patterns.push(pattern);
    }
    
    await this.storage.save('patterns', this.memory.patterns);
  }

  // 获取用户偏好
  getUserPreference(key: string): any {
    return this.memory.userProfile.preferences[key];
  }

  // 加载持久化数据
  async load() {
    const profile = await this.storage.load('userProfile');
    const knowledge = await this.storage.load('knowledgeBase');
    const patterns = await this.storage.load('patterns');
    
    if (profile) this.memory.userProfile = profile;
    if (knowledge) this.memory.knowledgeBase = knowledge;
    if (patterns) this.memory.patterns = patterns;
  }
}
```

---

## 🔍 4. 向量记忆 (Vector Memory)

### 定义
基于语义相似度的记忆检索，使用向量嵌入技术。

### 实现

```typescript
import { OpenAI } from 'openai';

class VectorMemorySystem {
  private openai: OpenAI;
  private vectors: Map<string, VectorEntry>;
  private dimension: number = 1536; // OpenAI embedding维度

  constructor(apiKey: string) {
    this.openai = new OpenAI({ apiKey });
    this.vectors = new Map();
  }

  // 生成向量嵌入
  async embed(text: string): Promise<number[]> {
    const response = await this.openai.embeddings.create({
      model: 'text-embedding-3-small',
      input: text,
    });
    
    return response.data[0].embedding;
  }

  // 添加记忆向量
  async addMemory(id: string, content: string, metadata: any = {}) {
    const embedding = await this.embed(content);
    
    this.vectors.set(id, {
      id,
      content,
      embedding,
      metadata,
      timestamp: Date.now(),
    });
  }

  // 语义搜索
  async search(query: string, limit: number = 5): Promise<SearchResult[]> {
    const queryEmbedding = await this.embed(query);
    const results: SearchResult[] = [];
    
    // 计算相似度
    for (const [id, entry] of this.vectors.entries()) {
      const similarity = this.cosineSimilarity(queryEmbedding, entry.embedding);
      
      results.push({
        id,
        content: entry.content,
        score: similarity,
        metadata: entry.metadata,
      });
    }
    
    // 排序并返回top K
    return results
      .sort((a, b) => b.score - a.score)
      .slice(0, limit);
  }

  // 余弦相似度计算
  private cosineSimilarity(a: number[], b: number[]): number {
    let dotProduct = 0;
    let normA = 0;
    let normB = 0;
    
    for (let i = 0; i < a.length; i++) {
      dotProduct += a[i] * b[i];
      normA += a[i] * a[i];
      normB += b[i] * b[i];
    }
    
    return dotProduct / (Math.sqrt(normA) * Math.sqrt(normB));
  }

  // 删除记忆
  deleteMemory(id: string) {
    this.vectors.delete(id);
  }

  // 清理过期记忆
  cleanup(maxAge: number) {
    const now = Date.now();
    
    for (const [id, entry] of this.vectors.entries()) {
      if (now - entry.timestamp > maxAge) {
        this.vectors.delete(id);
      }
    }
  }
}

interface VectorEntry {
  id: string;
  content: string;
  embedding: number[];
  metadata: any;
  timestamp: number;
}

interface SearchResult {
  id: string;
  content: string;
  score: number;
  metadata: any;
}
```

---

## 🧩 5. 记忆检索策略

### 多策略检索

```typescript
class MemoryRetrieval {
  private workingMemory: WorkingMemoryManager;
  private shortTermMemory: ShortTermMemoryManager;
  private longTermMemory: LongTermMemoryManager;
  private vectorMemory: VectorMemorySystem;

  // 综合检索
  async retrieve(query: string, context: any): Promise<RetrievalResult> {
    const results: MemoryItem[] = [];
    
    // 1. 从工作记忆检索
    const workingResults = this.retrieveFromWorkingMemory(query, context);
    results.push(...workingResults);
    
    // 2. 从短期记忆检索
    const shortTermResults = await this.retrieveFromShortTerm(query);
    results.push(...shortTermResults);
    
    // 3. 从长期记忆检索
    const longTermResults = await this.retrieveFromLongTerm(query);
    results.push(...longTermResults);
    
    // 4. 向量检索
    const vectorResults = await this.vectorMemory.search(query, 5);
    results.push(...vectorResults);
    
    // 5. 排序和去重
    const ranked = this.rankResults(results, query);
    const deduplicated = this.deduplicate(ranked);
    
    return {
      items: deduplicated.slice(0, 10),
      total: deduplicated.length,
      sources: {
        working: workingResults.length,
        shortTerm: shortTermResults.length,
        longTerm: longTermResults.length,
        vector: vectorResults.length,
      },
    };
  }

  // 从工作记忆检索
  private retrieveFromWorkingMemory(query: string, context: any): MemoryItem[] {
    const items: MemoryItem[] = [];
    
    // 检查当前任务相关性
    if (this.isRelevant(query, context.currentTask)) {
      items.push({
        type: 'working',
        content: context.currentTask,
        score: 1.0,
        source: 'current_task',
      });
    }
    
    // 检查变量
    for (const [key, value] of context.variables) {
      if (this.isRelevant(query, value)) {
        items.push({
          type: 'working',
          content: `${key}: ${value}`,
          score: 0.9,
          source: 'variable',
        });
      }
    }
    
    return items;
  }

  // 从短期记忆检索
  private async retrieveFromShortTerm(query: string): Promise<MemoryItem[]> {
    const items: MemoryItem[] = [];
    const history = this.shortTermMemory.getRecentHistory(20);
    
    for (const message of history) {
      const relevance = this.calculateRelevance(query, message.content);
      
      if (relevance > 0.5) {
        items.push({
          type: 'short_term',
          content: message.content,
          score: relevance,
          source: 'conversation',
          timestamp: message.timestamp,
        });
      }
    }
    
    return items;
  }

  // 从长期记忆检索
  private async retrieveFromLongTerm(query: string): Promise<MemoryItem[]> {
    return await this.longTermMemory.retrieveRelevantMemories(query, 5);
  }

  // 计算相关性
  private calculateRelevance(query: string, content: string): number {
    // 简化的关键词匹配
    const queryWords = query.toLowerCase().split(' ');
    const contentWords = content.toLowerCase().split(' ');
    
    let matchCount = 0;
    for (const word of queryWords) {
      if (contentWords.includes(word)) {
        matchCount++;
      }
    }
    
    return matchCount / queryWords.length;
  }

  // 检查相关性
  private isRelevant(query: string, content: string): boolean {
    return this.calculateRelevance(query, content) > 0.5;
  }

  // 排序结果
  private rankResults(results: MemoryItem[], query: string): MemoryItem[] {
    return results.sort((a, b) => {
      // 综合评分 = 相关性 * 权重 + 时间衰减
      const scoreA = a.score * this.getWeight(a.type) + this.getTimeDecay(a.timestamp);
      const scoreB = b.score * this.getWeight(b.type) + this.getTimeDecay(b.timestamp);
      
      return scoreB - scoreA;
    });
  }

  // 获取权重
  private getWeight(type: string): number {
    const weights = {
      working: 1.0,
      short_term: 0.8,
      long_term: 0.7,
      vector: 0.6,
    };
    
    return weights[type] || 0.5;
  }

  // 时间衰减
  private getTimeDecay(timestamp?: number): number {
    if (!timestamp) return 0;
    
    const age = Date.now() - timestamp;
    const hours = age / (1000 * 60 * 60);
    
    // 指数衰减
    return Math.exp(-hours / 24); // 24小时半衰期
  }

  // 去重
  private deduplicate(results: MemoryItem[]): MemoryItem[] {
    const seen = new Set<string>();
    return results.filter(item => {
      const key = item.content.toLowerCase().trim();
      if (seen.has(key)) return false;
      seen.add(key);
      return true;
    });
  }
}

interface MemoryItem {
  type: string;
  content: string;
  score: number;
  source: string;
  timestamp?: number;
}

interface RetrievalResult {
  items: MemoryItem[];
  total: number;
  sources: {
    working: number;
    shortTerm: number;
    longTerm: number;
    vector: number;
  };
}
```

---

## 🔄 6. 记忆更新和遗忘

### 记忆巩固 (Consolidation)

```typescript
class MemoryConsolidation {
  // 将短期记忆转移到长期记忆
  async consolidate(sessionId: string) {
    const shortTerm = this.shortTermMemory.getSession(sessionId);
    
    // 1. 提取重要信息
    const importantInfo = this.extractImportantInfo(shortTerm);
    
    // 2. 生成摘要
    const summary = await this.generateSummary(shortTerm);
    
    // 3. 提取实体和关系
    const entities = await this.extractEntities(shortTerm);
    const relations = await this.extractRelations(shortTerm);
    
    // 4. 学习模式
    const patterns = await this.identifyPatterns(shortTerm);
    
    // 5. 存储到长期记忆
    await this.longTermMemory.addKnowledge({
      summary,
      entities,
      relations,
      patterns,
    });
    
    // 6. 清理短期记忆
    this.shortTermMemory.clearSession(sessionId);
  }

  // 提取重要信息
  private extractImportantInfo(session: Session): any[] {
    return session.messages.filter(msg => {
      // 基于规则判断重要性
      return (
        msg.role === 'user' ||
        msg.metadata?.important ||
        msg.tokens > 100
      );
    });
  }

  // 生成摘要
  private async generateSummary(session: Session): Promise<string> {
    // 使用AI生成摘要
    const prompt = `
      请总结以下对话的要点：
      ${session.messages.map(m => `${m.role}: ${m.content}`).join('\n')}
    `;
    
    return await this.aiService.generateSummary(prompt);
  }

  // 提取实体
  private async extractEntities(session: Session): Promise<Entity[]> {
    const entities: Entity[] = [];
    
    for (const message of session.messages) {
      // 使用NER提取实体
      const extracted = await this.nerService.extract(message.content);
      entities.push(...extracted);
    }
    
    return this.deduplicateEntities(entities);
  }

  // 识别模式
  private async identifyPatterns(session: Session): Promise<Pattern[]> {
    // 分析用户行为模式
    const patterns: Pattern[] = [];
    
    // 1. 话题模式
    const topicPattern = this.analyzeTopics(session);
    if (topicPattern) patterns.push(topicPattern);
    
    // 2. 时间模式
    const timePattern = this.analyzeTimePatterns(session);
    if (timePattern) patterns.push(timePattern);
    
    // 3. 查询模式
    const queryPattern = this.analyzeQueryPatterns(session);
    if (queryPattern) patterns.push(queryPattern);
    
    return patterns;
  }
}
```

### 记忆遗忘 (Forgetting)

```typescript
class MemoryForgetting {
  // 遗忘策略
  async forget() {
    // 1. 基于时间的遗忘
    this.timeBasedForgetting();
    
    // 2. 基于重要性的遗忘
    this.importanceBasedForgetting();
    
    // 3. 基于访问频率的遗忘
    this.frequencyBasedForgetting();
    
    // 4. 压缩记忆
    this.compressMemories();
  }

  // 时间衰减遗忘
  private timeBasedForgetting() {
    const now = Date.now();
    const halfLife = 30 * 24 * 60 * 60 * 1000; // 30天
    
    for (const [id, memory] of this.memories.entries()) {
      const age = now - memory.timestamp;
      const retentionProbability = Math.exp(-age / halfLife);
      
      // 随机决定是否遗忘
      if (Math.random() > retentionProbability) {
        this.memories.delete(id);
      }
    }
  }

  // 重要性遗忘
  private importanceBasedForgetting() {
    for (const [id, memory] of this.memories.entries()) {
      // 计算重要性分数
      const importance = this.calculateImportance(memory);
      
      // 低重要性的记忆更容易遗忘
      if (importance < 0.3) {
        this.memories.delete(id);
      }
    }
  }

  // 访问频率遗忘
  private frequencyBasedForgetting() {
    for (const [id, memory] of this.memories.entries()) {
      // 低频访问的记忆更容易遗忘
      if (memory.accessCount < 2 && this.isOld(memory)) {
        this.memories.delete(id);
      }
    }
  }

  // 压缩记忆
  private async compressMemories() {
    // 1. 聚类相似记忆
    const clusters = await this.clusterMemories();
    
    // 2. 为每个簇生成摘要
    for (const cluster of clusters) {
      const summary = await this.summarizeCluster(cluster);
      
      // 3. 用摘要替换详细记忆
      this.replaceWithSummary(cluster, summary);
    }
  }
}
```

---

## 🎯 7. 实际应用场景

### 场景1: 个性化对话

```typescript
class PersonalizedChat {
  private memory: MemorySystem;

  async chat(userMessage: string): Promise<string> {
    // 1. 检索相关记忆
    const memories = await this.memory.retrieve(userMessage);
    
    // 2. 构建上下文
    const context = this.buildContext(memories);
    
    // 3. 获取用户偏好
    const preferences = this.memory.getUserPreferences();
    
    // 4. 生成个性化回复
    const response = await this.generateResponse({
      message: userMessage,
      context,
      preferences,
    });
    
    // 5. 更新记忆
    await this.memory.addInteraction(userMessage, response);
    
    return response;
  }

  private buildContext(memories: MemoryItem[]): string {
    return memories
      .map(m => `[${m.type}] ${m.content}`)
      .join('\n');
  }
}
```

### 场景2: 任务提醒

```typescript
class TaskReminder {
  private memory: MemorySystem;

  async checkReminders() {
    const now = Date.now();
    const tasks = await this.memory.getTasks();
    
    for (const task of tasks) {
      // 检查是否需要提醒
      if (this.shouldRemind(task, now)) {
        // 检索相关上下文
        const context = await this.memory.retrieve(task.description);
        
        // 发送个性化提醒
        await this.sendReminder(task, context);
        
        // 更新任务状态
        await this.memory.updateTask(task.id, { reminded: true });
      }
    }
  }

  private shouldRemind(task: Task, now: number): boolean {
    const timeDiff = task.dueDate - now;
    
    // 提前1小时、1天、1周提醒
    const reminderTimes = [
      60 * 60 * 1000,      // 1小时
      24 * 60 * 60 * 1000, // 1天
      7 * 24 * 60 * 60 * 1000, // 1周
    ];
    
    return reminderTimes.some(time => 
      Math.abs(timeDiff - time) < 60 * 1000 // 1分钟误差
    );
  }
}
```

### 场景3: 学习助手

```typescript
class LearningAssistant {
  private memory: MemorySystem;

  async learn(topic: string, content: string) {
    // 1. 添加到知识库
    await this.memory.addKnowledge({
      topic,
      content,
      timestamp: Date.now(),
    });
    
    // 2. 提取关键概念
    const concepts = await this.extractConcepts(content);
    
    // 3. 关联已有知识
    for (const concept of concepts) {
      const related = await this.memory.retrieve(concept);
      await this.linkKnowledge(concept, related);
    }
    
    // 4. 生成复习计划
    const reviewPlan = await this.generateReviewPlan(topic);
    
    return reviewPlan;
  }

  async review(topic: string) {
    // 1. 检索相关知识
    const knowledge = await this.memory.retrieve(topic);
    
    // 2. 评估掌握程度
    const mastery = await this.assessMastery(knowledge);
    
    // 3. 生成测试题
    const questions = await this.generateQuestions(knowledge, mastery);
    
    return questions;
  }
}
```

---

## 📊 8. 记忆系统评估

### 评估指标

```typescript
class MemoryEvaluation {
  // 评估检索质量
  evaluateRetrieval(query: string, results: MemoryItem[], groundTruth: string[]) {
    // 1. 准确率 (Precision)
    const precision = this.calculatePrecision(results, groundTruth);
    
    // 2. 召回率 (Recall)
    const recall = this.calculateRecall(results, groundTruth);
    
    // 3. F1分数
    const f1 = 2 * (precision * recall) / (precision + recall);
    
    // 4. 平均倒数排名 (MRR)
    const mrr = this.calculateMRR(results, groundTruth);
    
    return {
      precision,
      recall,
      f1,
      mrr,
    };
  }

  // 评估记忆质量
  evaluateMemoryQuality() {
    return {
      // 容量
      capacity: this.calculateCapacity(),
      
      // 准确性
      accuracy: this.calculateAccuracy(),
      
      // 时效性
      freshness: this.calculateFreshness(),
      
      // 多样性
      diversity: this.calculateDiversity(),
    };
  }
}
```

---

## 🛠️ 9. 技术选型

### 向量数据库

| 数据库 | 特点 | 适用场景 |
|--------|------|----------|
| **Pinecone** | 云托管、高性能 | 生产环境 |
| **Weaviate** | 开源、功能丰富 | 本地部署 |
| **Milvus** | 分布式、可扩展 | 大规模 |
| **Qdrant** | 轻量级、Rust实现 | 移动端 |
| **Chroma** | Python原生、简单 | 快速原型 |

### 嵌入模型

| 模型 | 维度 | 性能 | 成本 |
|------|------|------|------|
| **OpenAI text-embedding-3-small** | 1536 | ⭐⭐⭐⭐ | $ |
| **OpenAI text-embedding-3-large** | 3072 | ⭐⭐⭐⭐⭐ | $$ |
| **Cohere embed-v3** | 1024 | ⭐⭐⭐⭐ | $ |
| **Google Gecko** | 768 | ⭐⭐⭐⭐ | Free |
| **本地模型** | 可变 | ⭐⭐⭐ | Free |

---

## 💡 10. 最佳实践

### 1. 记忆分层

```typescript
// ✅ Good
const memory = new HierarchicalMemory({
  working: { maxSize: 10, ttl: 5 * 60 * 1000 },
  shortTerm: { maxSize: 100, ttl: 24 * 60 * 60 * 1000 },
  longTerm: { persistence: true, compression: true },
});

// ❌ Bad
const memory = new SimpleMemory({ maxSize: 1000 });
```

### 2. 向量索引优化

```typescript
// 使用HNSW索引提高检索速度
const vectorDB = new VectorDB({
  index: 'hnsw',
  parameters: {
    M: 16,          // 连接数
    efConstruction: 200,
    efSearch: 50,
  },
});
```

### 3. 异步处理

```typescript
// ✅ Good - 异步添加记忆
async function handleUserMessage(message: string) {
  // 立即响应
  const response = await generateResponse(message);
  
  // 异步更新记忆
  memory.addMemory(message).catch(console.error);
  
  return response;
}

// ❌ Bad - 同步阻塞
async function handleUserMessage(message: string) {
  await memory.addMemory(message); // 阻塞
  return await generateResponse(message);
}
```

### 4. 隐私保护

```typescript
// 敏感数据加密
class SecureMemory {
  private encryption: EncryptionService;

  async addMemory(content: string) {
    // 检测敏感信息
    const sensitive = await this.detectSensitive(content);
    
    if (sensitive) {
      // 加密存储
      const encrypted = await this.encryption.encrypt(content);
      await this.storage.save(encrypted);
    } else {
      await this.storage.save(content);
    }
  }
}
```

---

## 🎯 总结

### 核心要点

1. **分层设计** - 工作/短期/长期记忆各司其职
2. **向量检索** - 语义搜索提高相关性
3. **动态更新** - 记忆需要持续学习和遗忘
4. **个性化** - 根据用户特征调整记忆策略
5. **性能优化** - 异步处理、索引优化

### 实施路线

**Phase 1** (1周):
- 实现基础记忆存储
- 简单的关键词检索

**Phase 2** (2周):
- 添加向量嵌入
- 实现语义搜索

**Phase 3** (3周):
- 记忆巩固和遗忘
- 个性化优化

**Phase 4** (4周):
- 性能优化
- 生产环境部署

---

**记住**: 好的记忆系统不是存储所有信息，而是存储**有用的**信息，并能在**需要时**快速检索！

---

**更新日期**: 2026-02-27  
**适用人群**: AI应用开发者  
**难度**: ⭐⭐⭐⭐

#AI记忆 #向量检索 #智能体 #RAG
