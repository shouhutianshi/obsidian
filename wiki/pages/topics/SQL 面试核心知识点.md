---
title: SQL 面试核心知识点
tags:
  - topic
  - sql
  - interview
sources:
  - "[[DeepSeek]]"
created: 2026-04-14
---

# SQL 面试核心知识点

> 面向 SQL 初学者的 6 道经典面试题与参考回答。

## 1. SQL 分类

SQL（Structured Query Language）分为四大类：

| 类别 | 全称 | 作用 | 关键字 |
|------|------|------|--------|
| DDL | Data Definition Language | 定义数据库结构 | CREATE, ALTER, DROP |
| DML | Data Manipulation Language | 操作数据 | SELECT, INSERT, UPDATE, DELETE |
| DCL | Data Control Language | 控制权限 | GRANT, REVOKE |
| TCL | Transaction Control Language | 管理事务 | COMMIT, ROLLBACK, SAVEPOINT |

记忆要点：DDL 定义表结构，DML 操作表数据。

## 2. WHERE vs HAVING

> 口诀：WHERE 过滤行，HAVING 过滤组

- **WHERE**：分组前对原始行筛选，不能使用聚合函数
- **HAVING**：分组后对分组结果筛选，配合 GROUP BY，可使用聚合函数

```sql
SELECT customer_id, SUM(amount) as total
FROM orders
GROUP BY customer_id
HAVING SUM(amount) > 1000;
```

能用 WHERE 过滤的不要留到 HAVING，效率更高。

## 3. INNER JOIN vs LEFT JOIN

- **INNER JOIN**：只返回两表匹配的行
- **LEFT JOIN**：返回左表所有行，右表无匹配时显示 NULL

```sql
-- 查所有学生（包括没成绩的）
SELECT s.name, sc.score
FROM student s
LEFT JOIN score sc ON s.id = sc.student_id;
```

## 4. SQL 注入与防御

**风险**：拼接字符串导致恶意 SQL 执行
```
"SELECT * FROM user WHERE name = '" + userName + "'"
-- 输入 ' OR '1'='1 → 返回所有用户
```

**防御方法**（按优先级）：
1. **参数化查询（PreparedStatement）** — 最有效
2. 输入校验与转义
3. 最小化数据库账户权限

## 5. 每部门最高工资

**方法一 — 窗口函数（推荐）：**
```sql
SELECT department_id, name, salary
FROM (
    SELECT *,
           ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) as rn
    FROM employee
) t
WHERE rn = 1;
```

**方法二 — 相关子查询：**
```sql
SELECT e1.department_id, e1.name, e1.salary
FROM employee e1
WHERE e1.salary = (
    SELECT MAX(e2.salary)
    FROM employee e2
    WHERE e2.department_id = e1.department_id
);
```

窗口函数性能更好、更简洁。

## 6. UNION vs UNION ALL

| 操作 | 去重 | 排序 | 性能 |
|------|------|------|------|
| UNION | 自动去重 | 排序 | 较差 |
| UNION ALL | 不去重 | 不排序 | 更好 |

不需要去重时优先用 UNION ALL。

## SQL 执行顺序

FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT

## 相关概念

- [[数据库主从复制]]
