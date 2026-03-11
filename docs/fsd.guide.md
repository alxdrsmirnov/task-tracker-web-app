# Feature-Sliced Design (FSD) — Гайд

## Что такое FSD

Feature-Sliced Design — архитектурная методология для фронтенд-приложений. Определяет строгие правила декомпозиции кода на **слои**, **слайсы** и **сегменты**, обеспечивая предсказуемую структуру проекта.

**Ключевые принципы:**

- **Изоляция** — каждый модуль инкапсулирует свою логику и предоставляет наружу только публичный API
- **Предсказуемость** — любой разработчик знает, где искать конкретный код
- **Масштабируемость** — новый функционал добавляется без рефакторинга существующего кода
- **Контролируемые зависимости** — строгие правила импортов предотвращают спагетти-связи

**Три уровня организации:**

```
src/
├── {layer}/          ← Слой (shared, entities, features, widgets, pages, app)
│   ├── {slice}/      ← Слайс (конкретная сущность / фича / страница)
│   │   ├── {segment} ← Сегмент (ui, model, api, lib, config, types)
```

---

## Слои — обзор

| Слой | Назначение |
|------|------------|
| `shared` | Переиспользуемый код без привязки к бизнес-логике: UI-kit, утилиты, API-клиент, типы, константы |
| `entities` | Бизнес-сущности предметной области (Task, User, Project). Содержат тип, модель данных, UI-отображение сущности |
| `features` | Действия пользователя, изменяющие состояние. Одна фича = одно действие (создать задачу, отфильтровать список) |
| `widgets` | Самостоятельные блоки интерфейса. Композиция entities + features в готовые секции страницы |
| `pages` | Страницы приложения. Композиция widgets, привязка к маршрутам |
| `app` | Инициализация приложения: провайдеры, роутер, глобальные стили, конфигурация |

---

## Направления импортов

Слой может импортировать **только из нижележащих** слоёв. Импорт «вверх» или между слайсами одного слоя — запрещён.

```
app         ← может импортировать всё
  ↑
pages       ← widgets, features, entities, shared
  ↑
widgets     ← features, entities, shared
  ↑
features    ← entities, shared
  ↑
entities    ← shared
  ↑
shared      ← ничего (только внешние зависимости)
```

**Запрещено:**

- `entities/task/` → `entities/user/` (cross-import между слайсами)
- `shared/` → `entities/` (импорт вышестоящего слоя)
- `features/` → `widgets/` (импорт вышестоящего слоя)

**Исключение:** `shared` не содержит слайсов в классическом понимании — его сегменты (`ui`, `api`, `lib`) могут свободно импортировать друг друга.

---

## Конвенции

### Структура слайса

Каждый слайс может содержать следующие сегменты:

| Сегмент | Содержимое |
|---------|-----------|
| `ui/` | Vue-компоненты (`.vue`-файлы) |
| `model/` | Pinia-сторы, бизнес-логика, composables |
| `api/` | Запросы к серверу, DTO-маппинг |
| `lib/` | Вспомогательные утилиты, специфичные для слайса |
| `config/` | Константы, конфигурации |
| `types/` | TypeScript-типы и интерфейсы (файлы `*.types.ts`) |

Не каждый сегмент обязателен — создавайте только те, которые нужны.

### Public API

Каждый слайс предоставляет наружу только то, что экспортирует через `index.ts`:

```
entities/task/
├── ui/
├── model/
├── types/
└── index.ts        ← единственная точка входа
```

Внешний код импортирует **только** через public API:

```typescript
// Правильно
import { TaskCard, useTaskStore } from '@/entities/task'

// Неправильно — прямой доступ к внутренностям слайса
import TaskCard from '@/entities/task/ui/TaskCard.vue'
```

### Именование

- **Папки слайсов** — `kebab-case`: `create-task`, `task-list`, `user-profile`
- **Vue-компоненты** — `PascalCase`: `TaskCard.vue`, `CreateTaskForm.vue`
- **Сторы** — `{slice}.store.ts`: `task.store.ts`, `user.store.ts`
- **Типы** — `{slice}.types.ts`: `task.types.ts`
- **API** — `{slice}.api.ts`: `task.api.ts`
- **Composables** — `use{Name}.ts`: `useTaskFilters.ts`
- **Утилиты** — описательное имя: `formatDate.ts`, `validateEmail.ts`

### Типы

- Типы живут в отдельных файлах `*.types.ts` внутри сегмента `types/`
- Никогда не смешивать типы с реализацией в одном файле
- Запрещено использовать `any`
- Приведение типов (`as T`) — только с явного разрешения

### Cross-imports

- Слайсы **одного слоя** не могут импортировать друг из друга
- Если двум слайсам нужен общий код — он выносится на слой ниже
- Если `entities/task` и `entities/project` нуждаются в общем типе — он выносится в `shared/types/`

---

## Слои — подробно

### `shared`

Фундамент приложения. Код, не привязанный к бизнес-логике и переиспользуемый по всему проекту.

**Не содержит слайсов** — только сегменты на верхнем уровне.

```
shared/
├── ui/                  ← переиспользуемые UI-компоненты
│   ├── AppButton.vue
│   ├── AppInput.vue
│   ├── AppModal.vue
│   └── index.ts
├── api/                 ← HTTP-клиент, интерцепторы
│   ├── http-client.ts
│   └── index.ts
├── lib/                 ← утилиты общего назначения
│   ├── formatDate.ts
│   ├── debounce.ts
│   └── index.ts
├── types/               ← общие типы
│   ├── common.types.ts
│   └── index.ts
└── config/              ← глобальные константы, env-переменные
    ├── env.ts
    └── index.ts
```

**Можно:**
- UI-примитивы без бизнес-смысла (кнопки, инпуты, модалки)
- HTTP-клиент, обёртки над `fetch`/`axios`
- Утилиты: форматирование дат, валидаторы, debounce/throttle
- Общие TypeScript-типы (`Nullable<T>`, `ApiResponse<T>`)

**Нельзя:**
- Компоненты с бизнес-логикой (`TaskCard` — это `entities`)
- Сторы с данными предметной области
- Импорты из вышестоящих слоёв

---

### `entities`

Бизнес-сущности предметной области. Каждый слайс — одна сущность (Task, User, Project).

Содержит **данные** и **отображение** сущности, но **не действия** над ней.

```
entities/
├── task/
│   ├── ui/
│   │   ├── TaskCard.vue
│   │   ├── TaskStatusBadge.vue
│   │   └── index.ts
│   ├── model/
│   │   ├── task.store.ts
│   │   └── index.ts
│   ├── api/
│   │   ├── task.api.ts
│   │   └── index.ts
│   ├── types/
│   │   ├── task.types.ts
│   │   └── index.ts
│   └── index.ts
├── user/
│   └── ...
└── project/
    └── ...
```

**Можно:**
- Тип сущности и её варианты (`Task`, `TaskStatus`, `TaskPriority`)
- Компоненты отображения сущности (`TaskCard`, `TaskStatusBadge`)
- Стор с состоянием сущности (список задач, текущая задача)
- API-запросы для получения данных сущности

**Нельзя:**
- Пользовательские действия (`createTask`, `deleteTask` — это `features`)
- Формы для создания/редактирования (это `features`)
- Импорт из других слайсов entities

---

### `features`

Пользовательские действия и сценарии взаимодействия. Одна фича = одно конкретное действие.

```
features/
├── create-task/
│   ├── ui/
│   │   ├── CreateTaskForm.vue
│   │   └── index.ts
│   ├── model/
│   │   ├── create-task.store.ts
│   │   └── index.ts
│   ├── api/
│   │   ├── create-task.api.ts
│   │   └── index.ts
│   ├── types/
│   │   ├── create-task.types.ts
│   │   └── index.ts
│   └── index.ts
├── filter-tasks/
│   └── ...
├── assign-task/
│   └── ...
└── auth/
    └── ...
```

**Можно:**
- Форма создания/редактирования (`CreateTaskForm`)
- Кнопка действия (`DeleteTaskButton`)
- Стор с состоянием формы/процесса
- API-запрос мутации (POST, PUT, DELETE)
- Composable с логикой действия

**Нельзя:**
- Отображение сущности без действия (это `entities`)
- Компоновка нескольких фич (это `widgets`)
- Импорт из `widgets` или `pages`

---

### `widgets`

Самостоятельные, композитные блоки интерфейса. Собирают entities и features в готовые секции страницы.

```
widgets/
├── task-list/
│   ├── ui/
│   │   ├── TaskList.vue
│   │   └── index.ts
│   ├── model/
│   │   ├── task-list.store.ts
│   │   └── index.ts
│   └── index.ts
├── task-board/
│   └── ...
├── app-header/
│   └── ...
└── app-sidebar/
    └── ...
```

**Можно:**
- Композиция `TaskCard` (entities) + `DeleteTaskButton` (features) в единый список
- Логика координации между несколькими entities/features
- Раскладка (layout) секции

**Нельзя:**
- Бизнес-логика, не связанная с композицией (это entities/features)
- Привязка к конкретному маршруту (это pages)
- Дублирование логики из entities/features

---

### `pages`

Страницы приложения. Каждый слайс — один маршрут (или группа связанных маршрутов).

Страница компонует widgets и привязывает их к маршруту.

```
pages/
├── tasks/
│   ├── ui/
│   │   ├── TasksPage.vue
│   │   └── index.ts
│   └── index.ts
├── task-detail/
│   ├── ui/
│   │   ├── TaskDetailPage.vue
│   │   └── index.ts
│   └── index.ts
└── settings/
    └── ...
```

**Можно:**
- Компоновка widgets на странице
- Получение параметров маршрута и передача в widgets
- Lazy-loading через `defineAsyncComponent` / динамический `import()`

**Нельзя:**
- Бизнес-логика (выносится в entities/features)
- Сложная вёрстка компонентов (выносится в widgets)
- Прямое использование entities/features вместо widgets (допустимо для простых случаев)

---

### `app`

Верхний слой. Инициализация приложения, глобальная конфигурация.

**Не содержит слайсов.** Структурируется по сегментам.

```
app/
├── main.ts              ← точка входа
├── App.vue              ← корневой компонент
├── router/
│   └── router.ts        ← конфигурация Vue Router
├── store/
│   └── app.store.ts     ← глобальный стор (если нужен)
└── styles/
    └── style.css         ← глобальные стили
```

**Можно:**
- Создание и монтирование Vue-приложения
- Подключение плагинов (Pinia, Vue Router, PrimeVue)
- Конфигурация роутера со всеми маршрутами
- Глобальные стили и CSS-переменные
- Глобальные провайдеры / middleware

**Нельзя:**
- Бизнес-логика
- UI-компоненты (кроме корневого `App.vue`)

---

## Примеры

### entities/task

```
entities/task/
├── ui/
│   ├── TaskCard.vue
│   ├── TaskStatusBadge.vue
│   └── index.ts
├── model/
│   ├── task.store.ts
│   └── index.ts
├── api/
│   ├── task.api.ts
│   └── index.ts
├── types/
│   ├── task.types.ts
│   └── index.ts
└── index.ts
```

**`types/task.types.ts`**

```typescript
export type TaskId = string

export type TaskStatus = 'todo' | 'in-progress' | 'done'

export type TaskPriority = 'low' | 'medium' | 'high'

export interface Task {
  id: TaskId
  title: string
  description: string
  status: TaskStatus
  priority: TaskPriority
  assigneeId: string | null
  createdAt: string
  updatedAt: string
}
```

**`model/task.store.ts`**

```typescript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import { taskApi } from '../api'
import type { Task, TaskId } from '../types'

export const useTaskStore = defineStore('entities/task', () => {
  const tasks = ref<Task[]>([])
  const isLoading = ref(false)

  const taskById = computed(() => {
    const map = new Map<TaskId, Task>()
    for (const task of tasks.value) {
      map.set(task.id, task)
    }
    return map
  })

  async function fetchTasks() {
    isLoading.value = true
    try {
      tasks.value = await taskApi.getAll()
    } finally {
      isLoading.value = false
    }
  }

  return { tasks, isLoading, taskById, fetchTasks }
})
```

**`api/task.api.ts`**

```typescript
import { httpClient } from '@/shared/api'
import type { Task } from '../types'

export const taskApi = {
  getAll(): Promise<Task[]> {
    return httpClient.get('/tasks')
  },

  getById(id: string): Promise<Task> {
    return httpClient.get(`/tasks/${id}`)
  },
}
```

**`ui/TaskCard.vue`**

```vue
<script setup lang="ts">
import type { Task } from '../types'

defineProps<{
  task: Task
}>()
</script>

<template>
  <div class="task-card">
    <h3>{{ task.title }}</h3>
    <p>{{ task.description }}</p>
    <TaskStatusBadge :status="task.status" />
  </div>
</template>
```

**`index.ts`**

```typescript
export { TaskCard, TaskStatusBadge } from './ui'
export { useTaskStore } from './model'
export { taskApi } from './api'
export type { Task, TaskId, TaskStatus, TaskPriority } from './types'
```

---

### features/create-task

```
features/create-task/
├── ui/
│   ├── CreateTaskForm.vue
│   └── index.ts
├── model/
│   ├── create-task.store.ts
│   └── index.ts
├── api/
│   ├── create-task.api.ts
│   └── index.ts
├── types/
│   ├── create-task.types.ts
│   └── index.ts
└── index.ts
```

**`types/create-task.types.ts`**

```typescript
import type { TaskPriority } from '@/entities/task'

export interface CreateTaskPayload {
  title: string
  description: string
  priority: TaskPriority
  assigneeId: string | null
}
```

**`api/create-task.api.ts`**

```typescript
import { httpClient } from '@/shared/api'
import type { Task } from '@/entities/task'
import type { CreateTaskPayload } from '../types'

export const createTaskApi = {
  create(payload: CreateTaskPayload): Promise<Task> {
    return httpClient.post('/tasks', payload)
  },
}
```

**`model/create-task.store.ts`**

```typescript
import { defineStore } from 'pinia'
import { ref } from 'vue'
import { useTaskStore } from '@/entities/task'
import { createTaskApi } from '../api'
import type { CreateTaskPayload } from '../types'

export const useCreateTask = defineStore('features/create-task', () => {
  const isPending = ref(false)
  const error = ref<string | null>(null)

  async function create(payload: CreateTaskPayload) {
    isPending.value = true
    error.value = null
    try {
      await createTaskApi.create(payload)
      await useTaskStore().fetchTasks()
    } catch (e) {
      error.value = e instanceof Error ? e.message : 'Unknown error'
      throw e
    } finally {
      isPending.value = false
    }
  }

  return { isPending, error, create }
})
```

**`ui/CreateTaskForm.vue`**

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { useCreateTask } from '../model'
import type { CreateTaskPayload } from '../types'

const store = useCreateTask()

const form = ref<CreateTaskPayload>({
  title: '',
  description: '',
  priority: 'medium',
  assigneeId: null,
})

async function onSubmit() {
  await store.create(form.value)
}
</script>

<template>
  <form @submit.prevent="onSubmit">
    <InputText v-model="form.title" placeholder="Название задачи" />
    <Textarea v-model="form.description" placeholder="Описание" />
    <Select v-model="form.priority" :options="['low', 'medium', 'high']" />
    <Button type="submit" label="Создать" :loading="store.isPending" />
    <Message v-if="store.error" severity="error">{{ store.error }}</Message>
  </form>
</template>
```

**`index.ts`**

```typescript
export { CreateTaskForm } from './ui'
export { useCreateTask } from './model'
export type { CreateTaskPayload } from './types'
```

---

### widgets/task-list

```
widgets/task-list/
├── ui/
│   ├── TaskList.vue
│   └── index.ts
└── index.ts
```

**`ui/TaskList.vue`**

```vue
<script setup lang="ts">
import { onMounted } from 'vue'
import { TaskCard, useTaskStore } from '@/entities/task'
import { CreateTaskForm } from '@/features/create-task'

const taskStore = useTaskStore()

onMounted(() => {
  taskStore.fetchTasks()
})
</script>

<template>
  <section>
    <h2>Задачи</h2>
    <CreateTaskForm />
    <div v-if="taskStore.isLoading">Загрузка...</div>
    <div v-else>
      <TaskCard
        v-for="task in taskStore.tasks"
        :key="task.id"
        :task="task"
      />
    </div>
  </section>
</template>
```

**`index.ts`**

```typescript
export { TaskList } from './ui'
```

---

### pages/tasks

```
pages/tasks/
├── ui/
│   ├── TasksPage.vue
│   └── index.ts
└── index.ts
```

**`ui/TasksPage.vue`**

```vue
<script setup lang="ts">
import { TaskList } from '@/widgets/task-list'
</script>

<template>
  <main>
    <h1>Мои задачи</h1>
    <TaskList />
  </main>
</template>
```

**`index.ts`**

```typescript
export { TasksPage } from './ui'
```

---

### shared/api и shared/ui

```
shared/
├── api/
│   ├── http-client.ts
│   └── index.ts
└── ui/
    ├── AppButton.vue
    ├── AppModal.vue
    └── index.ts
```

**`api/http-client.ts`**

```typescript
const BASE_URL = import.meta.env.VITE_API_URL ?? '/api'

async function request<T>(endpoint: string, options?: RequestInit): Promise<T> {
  const response = await fetch(`${BASE_URL}${endpoint}`, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  })

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`)
  }

  return response.json()
}

export const httpClient = {
  get: <T>(url: string) => request<T>(url),
  post: <T>(url: string, body: unknown) =>
    request<T>(url, { method: 'POST', body: JSON.stringify(body) }),
  put: <T>(url: string, body: unknown) =>
    request<T>(url, { method: 'PUT', body: JSON.stringify(body) }),
  delete: <T>(url: string) =>
    request<T>(url, { method: 'DELETE' }),
}
```
