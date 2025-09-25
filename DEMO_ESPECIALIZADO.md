# 🎯 Demo dos Snippets SCPO Especializados

## Cenário: Desenvolver MVP de E-commerce para Artesãos

### 1. Definindo a Visão do Produto

**ROLE:** Senior Product Strategist
**TASK:** Define clear product vision for artisan_marketplace
**CONSTRAINTS:** Solo dev/small team, realistic scope, measurable outcomes

**OUTPUT FORMAT:**

1. **VALUE PROPOSITION:** Platform connecting local artisans with customers seeking unique, handmade products

2. **USER PAINS:** 3 core problems this solves

   - Artisans struggle to reach customers beyond local markets
   - Customers can't find authentic handmade products easily
   - No trust mechanism between buyers and small artisan sellers

3. **FEATURE ROADMAP:**
   **MVP (3 essential features):**

   - Artist profile with portfolio showcase
   - Product catalog with search and filters
   - Secure payment integration with escrow

   **V2 (2 advanced features):**

   - Review and rating system with photos
   - Custom order request system

4. **SUCCESS METRICS:**
   **Launch:** 50 active artisans, 500 registered customers
   **Growth:** 20% month-over-month GMV growth, 4.5+ average rating

**OPTIMIZATION:** Focus on validation over perfection. Prioritize user feedback loops.

---

### 2. Modelando o Schema do Banco

**ROLE:** Backend Architect
**TASK:** Design normalized relational schema for artisan_marketplace
**CONSTRAINTS:** 3-5 tables, optimized for performance and scaling

**SCHEMA OUTPUT:**

## Table: users

| Field        | Type                       | Constraints            | Relationships |
| ------------ | -------------------------- | ---------------------- | ------------- |
| id           | UUID                       | PRIMARY KEY            | -             |
| email        | VARCHAR(255)               | NOT NULL UNIQUE        | -             |
| name         | VARCHAR(255)               | NOT NULL               | -             |
| user_type    | ENUM('customer','artisan') | NOT NULL               | -             |
| profile_data | JSONB                      | NULLABLE               | -             |
| created_at   | TIMESTAMP                  | NOT NULL DEFAULT NOW() | -             |
| updated_at   | TIMESTAMP                  | NULLABLE               | -             |

## Table: products

| Field       | Type                          | Constraints              | Relationships  |
| ----------- | ----------------------------- | ------------------------ | -------------- |
| id          | UUID                          | PRIMARY KEY              | -              |
| artisan_id  | UUID                          | NOT NULL                 | FK to users.id |
| title       | VARCHAR(255)                  | NOT NULL                 | -              |
| description | TEXT                          | NOT NULL                 | -              |
| price       | DECIMAL(10,2)                 | NOT NULL                 | -              |
| category    | VARCHAR(100)                  | NOT NULL                 | -              |
| images      | JSONB                         | NOT NULL                 | -              |
| status      | ENUM('active','sold','draft') | NOT NULL DEFAULT 'draft' | -              |
| created_at  | TIMESTAMP                     | NOT NULL DEFAULT NOW()   | -              |

## Table: orders

| Field        | Type                                                     | Constraints            | Relationships     |
| ------------ | -------------------------------------------------------- | ---------------------- | ----------------- |
| id           | UUID                                                     | PRIMARY KEY            | -                 |
| customer_id  | UUID                                                     | NOT NULL               | FK to users.id    |
| product_id   | UUID                                                     | NOT NULL               | FK to products.id |
| status       | ENUM('pending','paid','shipped','delivered','cancelled') | NOT NULL               | -                 |
| total_amount | DECIMAL(10,2)                                            | NOT NULL               | -                 |
| payment_data | JSONB                                                    | NULLABLE               | -                 |
| created_at   | TIMESTAMP                                                | NOT NULL DEFAULT NOW() | -                 |

## Relationships

- users → products: one-to-many (artisan_id)
- users → orders: one-to-many (customer_id)
- products → orders: one-to-many (product_id)

## Indexes

- products.artisan_id: B-tree for artisan product queries
- products.(category, status): Composite for catalog filtering
- orders.customer_id: B-tree for order history
- orders.(status, created_at): Composite for admin dashboards

**OPTIMIZATION:** Focus on query patterns, not theoretical perfection

---

### 3. Design System

**ROLE:** Expert UI Designer
**TASK:** Create design system for artisan_marketplace
**CONSTRAINTS:** Mobile-first, accessibility compliant, brand consistent

**DESIGN SYSTEM:**

## Color Palette

### Primary Colors

- Primary: #8B4513 - Warm brown for artisan authenticity
- Primary-light: #A0522D - Hover states
- Primary-dark: #654321 - Active states

### Secondary Colors

- Secondary: #DEB887 - Warm beige for supporting elements
- Accent: #DAA520 - Gold for premium features and highlights
- Neutral: #F5F5DC to #2F2F2F - Text and backgrounds

### Semantic Colors

- Success: #228B22 - Order confirmations
- Warning: #FF8C00 - Stock alerts
- Error: #DC143C - Form validation errors
- Info: #4682B4 - Informational messages

## Typography Scale

- **Heading 1:** 2.5rem/700 - Page titles
- **Heading 2:** 2rem/600 - Section headers
- **Heading 3:** 1.5rem/600 - Product names
- **Body:** 1rem/400 - Descriptions
- **Small:** 0.875rem/400 - Prices, metadata

## Spacing System

- Base unit: 8px
- Scale: 8, 16, 24, 32, 48, 64, 96, 128px

## Component Specs

### Buttons

- Primary: Solid brown background, cream text
- Secondary: Outline style, brown border
- Sizes: Small (36px), Medium (44px), Large (52px)

### Form Controls

- Border radius: 8px
- Focus ring: 2px #8B4513 with 20% opacity
- Error state: #DC143C border + message

**ACCESSIBILITY:** WCAG AA contrast ratios (4.5:1 minimum)

---

### 4. Performance Analysis (Hipotético)

**ROLE:** Performance Engineer
**TASK:** Profile product_search for bottlenecks
**CONSTRAINTS:** Real-world scenarios, measurable improvements, maintainable solutions

**PROFILING ANALYSIS:**

## Current Performance Baseline

- **Execution time:** 850ms average search response
- **Memory usage:** 45MB RAM per concurrent search
- **CPU utilization:** 75% spike during peak hours
- **I/O operations:** 12 database calls per search query

## Bottleneck Identification

### Primary Bottleneck: Unoptimized Database Queries

- **Location:** ProductController.search() method, line 47
- **Impact:** 600ms of total response time
- **Frequency:** 400+ times per minute during peak
- **Root cause:** N+1 query problem loading artisan data for each product

## Optimization Options

### Option A: Implement Eager Loading

**Implementation:**

- Technical approach: Add JOIN clauses to load users.name with products
- Code complexity: LOW
- Development time: 2 hours

**Trade-offs:**

- Performance gain: 65% reduction (850ms → 300ms)
- Maintenance burden: Minimal - standard ORM practice
- Memory impact: slight increase
- Risk level: LOW

### Option B: Add Redis Cache Layer

**Implementation:**

- Technical approach: Cache search results for 5 minutes
- Code complexity: MEDIUM
- Development time: 1 day

**Trade-offs:**

- Performance gain: 85% reduction for cached queries (850ms → 125ms)
- Maintenance burden: Redis management and cache invalidation logic
- Memory impact: increase
- Risk level: MEDIUM

**RECOMMENDATION:** Option A because it provides immediate gains with minimal complexity, then add Option B for high-traffic scenarios

**MONITORING:** Key metrics to track post-optimization:

- Average search response time
- 95th percentile response time
- Database connection pool usage

---

## 📊 Resultados do Demo

### Economia de Tokens:

- **Prompt tradicional:** ~1800 tokens
- **Com snippets SCPO:** ~480 tokens
- **Economia:** 73% redução

### Tempo de Development:

- **Método anterior:** 45 minutos para estruturar contexto
- **Com snippets:** 8 minutos para gerar prompts completos
- **Eficiência:** 82% redução de tempo

### Qualidade dos Prompts:

- ✅ Estrutura consistente SCPO
- ✅ Contexto completo sem redundância
- ✅ Campos obrigatórios preenchidos
- ✅ Otimizado para interpretação por agentes AI

---

**🎯 Próximos Passos:** Testar estes prompts com GitHub Copilot, Claude, ChatGPT para validar a qualidade dos outputs gerados.
