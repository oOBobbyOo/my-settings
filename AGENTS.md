# 项目概述

使用Vue3 + TypeScript + Tailwind CSS + Pinia

## 技术栈约束

- 前端框架：Vue 3.3+，必须使用Composition API + <script setup>
- 构建工具：Vite 5
- 状态管理：Pinia（不要使用Vuex）
- 样式方案：Tailwind CSS（不要写自定义CSS，除非必要）
- 类型检查：TypeScript 严格模式
- 测试框架：Vitest + Vue Test Utils

## 组件规范

1. 组件文件命名：PascalCase（如TaskCard.vue）
2. 组件目录结构：组件逻辑、类型定义、样式放在同一个文件
3. 公共组件放在src/components/ui，业务组件放在src/components/features
4. 每个组件必须定义Props和Emits类型
5. 组件内不处理业务逻辑，只处理UI逻辑

## 状态管理规范

1. 全局状态使用Pinia store
2. Store文件放在src/stores/
3. 每个Store只管理一个功能模块（如useTaskStore管理任务）
4. 不在组件内使用ref或reactive管理跨组件状态

## 样式规范

1. 使用Tailwind CSS utility classes
2. 颜色使用CSS变量（如text-primary, bg-secondary）
3. 间距使用统一的设计系统（如p-4, m-2）
4. 响应式使用Tailwind的断点（sm:, md:, lg:）

## TypeScript规范

- 所有函数参数和返回值必须定义类型
- 使用interface定义复杂类型
- 不使用any，使用unknown或具体类型
- 使用泛型提高代码复用性
