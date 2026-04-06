<script setup lang="ts">
import { ref, computed, watch, nextTick } from "vue";

// -------------------------
// 型定義
// -------------------------

type Priority = "high" | "medium" | "low";

interface Task {
  id: number;
  title: string;
  done: boolean;
  priority: Priority;
  dueDate: string; // "YYYY-MM-DD" 形式
  order: number;   // ドラッグ&ドロップ用の並び順
}

// -------------------------
// 状態管理
// -------------------------

// localStorageから初期値を復元する
const loadTasks = (): Task[] => {
  const saved = localStorage.getItem("tasks");
  return saved ? JSON.parse(saved) : [];
};

const tasks = ref<Task[]>(loadTasks());
const newTitle = ref("");
const newPriority = ref<Priority>("medium");
const newDueDate = ref("");
const searchQuery = ref("");
const hideCompleted = ref(false);
const sortKey = ref<"priority" | "dueDate" | "order">("order");

// 編集中のタスクIDと編集中タイトルの管理
const editingId = ref<number | null>(null);
const editingTitle = ref("");

// ドラッグ&ドロップ用
const draggingId = ref<number | null>(null);

// IDの採番（タスクが空でも最大値から続きを採番）
let nextId = tasks.value.length > 0
  ? Math.max(...tasks.value.map((t) => t.id)) + 1
  : 1;

// -------------------------
// 永続化（watch）
// -------------------------

// tasks が変わるたびに localStorage に保存する
watch(
  tasks,
  (newTasks) => {
    localStorage.setItem("tasks", JSON.stringify(newTasks));
  },
  { deep: true }
);

// -------------------------
// 優先度ユーティリティ
// -------------------------

const priorityOrder: Record<Priority, number> = {
  high: 1,
  medium: 2,
  low: 3,
};

const priorityLabel: Record<Priority, string> = {
  high: "高",
  medium: "中",
  low: "低",
};

const priorityClass: Record<Priority, string> = {
  high: "priority-high",
  medium: "priority-medium",
  low: "priority-low",
};

// -------------------------
// computed（派生状態）
// -------------------------

// 期限切れかどうかを判定する
const isOverdue = (task: Task): boolean => {
  if (!task.dueDate || task.done) return false;
  return new Date(task.dueDate) < new Date(new Date().toDateString());
};

// 検索・完了非表示・ソートを適用したタスク一覧
const filteredTasks = computed(() => {
  let result = [...tasks.value];

  // 検索フィルタ
  if (searchQuery.value.trim()) {
    result = result.filter((t) =>
      t.title.includes(searchQuery.value.trim())
    );
  }

  // 完了済み非表示
  if (hideCompleted.value) {
    result = result.filter((t) => !t.done);
  }

  // ソート（優先度・期限・手動順）
  result.sort((a, b) => {
    if (sortKey.value === "priority") {
      return priorityOrder[a.priority] - priorityOrder[b.priority];
    }
    if (sortKey.value === "dueDate") {
      if (!a.dueDate) return 1;
      if (!b.dueDate) return -1;
      return a.dueDate.localeCompare(b.dueDate);
    }
    return a.order - b.order;
  });

  return result;
});

// 全件・完了件数・未完了件数
const totalCount = computed(() => tasks.value.length);
const doneCount = computed(() => tasks.value.filter((t) => t.done).length);
const remainingCount = computed(() => totalCount.value - doneCount.value);

// -------------------------
// タスク操作
// -------------------------

// タスクを追加する
const addTask = () => {
  if (newTitle.value.trim() === "") return;

  tasks.value.push({
    id: nextId++,
    title: newTitle.value.trim(),
    done: false,
    priority: newPriority.value,
    dueDate: newDueDate.value,
    order: tasks.value.length,
  });

  // 入力欄をリセット
  newTitle.value = "";
  newDueDate.value = "";
  newPriority.value = "medium";
};

// タスクを削除する
const removeTask = (id: number) => {
  tasks.value = tasks.value.filter((t) => t.id !== id);
};

// 完了状態をトグルする
const toggleDone = (id: number) => {
  const task = tasks.value.find((t) => t.id === id);
  if (task) task.done = !task.done;
};

// -------------------------
// インライン編集
// -------------------------

// 編集モードに入る（nextTickでinputにフォーカス）
const startEdit = async (task: Task) => {
  editingId.value = task.id;
  editingTitle.value = task.title;

  // DOMの更新を待ってからフォーカスを当てる
  await nextTick();
  const input = document.getElementById(`edit-${task.id}`) as HTMLInputElement;
  input?.focus();
};

// 編集を確定する
const confirmEdit = (id: number) => {
  const task = tasks.value.find((t) => t.id === id);
  if (task && editingTitle.value.trim()) {
    task.title = editingTitle.value.trim();
  }
  editingId.value = null;
};

// 編集をキャンセルする
const cancelEdit = () => {
  editingId.value = null;
};

// -------------------------
// ドラッグ&ドロップ
// -------------------------

const onDragStart = (id: number) => {
  draggingId.value = id;
};

const onDragOver = (e: DragEvent, targetId: number) => {
  e.preventDefault();
  if (draggingId.value === null || draggingId.value === targetId) return;

  // ドラッグ中のタスクと対象タスクのorderを入れ替える
  const dragging = tasks.value.find((t) => t.id === draggingId.value);
  const target = tasks.value.find((t) => t.id === targetId);
  if (dragging && target) {
    const tmp = dragging.order;
    dragging.order = target.order;
    target.order = tmp;
  }
};

const onDragEnd = () => {
  draggingId.value = null;
};
</script>

<template>
  <div class="app">
    <h1>Todo リスト</h1>

    <!-- タスク件数サマリ -->
    <div class="summary">
      <span>全 {{ totalCount }} 件</span>
      <span>未完了 {{ remainingCount }} 件</span>
      <span>完了 {{ doneCount }} 件</span>
    </div>

    <!-- タスク入力エリア -->
    <div class="input-area">
      <input
        v-model="newTitle"
        type="text"
        placeholder="タスクを入力..."
        @keyup.enter="addTask"
      />
      <select v-model="newPriority">
        <option value="high">高</option>
        <option value="medium">中</option>
        <option value="low">低</option>
      </select>
      <input v-model="newDueDate" type="date" />
      <button @click="addTask">追加</button>
    </div>

    <!-- 検索・フィルタ・ソート -->
    <div class="controls">
      <input
        v-model="searchQuery"
        type="text"
        placeholder="検索..."
        class="search"
      />
      <label>
        <input v-model="hideCompleted" type="checkbox" />
        完了を非表示
      </label>
      <select v-model="sortKey">
        <option value="order">手動順</option>
        <option value="priority">優先度順</option>
        <option value="dueDate">期限順</option>
      </select>
    </div>

    <!-- タスク一覧 -->
    <ul v-if="filteredTasks.length > 0">
      <li
        v-for="task in filteredTasks"
        :key="task.id"
        :class="['task-item', { done: task.done, overdue: isOverdue(task) }]"
        draggable="true"
        @dragstart="onDragStart(task.id)"
        @dragover="onDragOver($event, task.id)"
        @dragend="onDragEnd"
      >
        <!-- 完了チェックボックス -->
        <input
          type="checkbox"
          :checked="task.done"
          @change="toggleDone(task.id)"
        />

        <!-- 優先度バッジ -->
        <span :class="['badge', priorityClass[task.priority]]">
          {{ priorityLabel[task.priority] }}
        </span>

        <!-- タイトル（通常表示 / 編集中で切り替え） -->
        <span
          v-if="editingId !== task.id"
          class="title"
          @dblclick="startEdit(task)"
        >
          {{ task.title }}
        </span>
        <input
          v-else
          :id="`edit-${task.id}`"
          v-model="editingTitle"
          class="edit-input"
          @keyup.enter="confirmEdit(task.id)"
          @keyup.escape="cancelEdit"
          @blur="confirmEdit(task.id)"
        />

        <!-- 期限表示 -->
        <span v-if="task.dueDate" class="due-date">
          {{ isOverdue(task) ? "⚠️" : "" }} {{ task.dueDate }}
        </span>

        <!-- 削除ボタン -->
        <button class="remove-btn" @click="removeTask(task.id)">削除</button>
      </li>
    </ul>

    <p v-else class="empty">タスクがありません。</p>
  </div>
</template>

<style scoped>
.app {
  max-width: 640px;
  margin: 40px auto;
  padding: 0 16px;
  font-family: sans-serif;
}

h1 {
  font-size: 1.5rem;
  margin-bottom: 16px;
}

/* サマリ */
.summary {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
  font-size: 0.9rem;
  color: #555;
}

/* 入力エリア */
.input-area {
  display: flex;
  gap: 8px;
  margin-bottom: 12px;
  flex-wrap: wrap;
}

.input-area input[type="text"] {
  flex: 1;
  min-width: 160px;
}

/* 検索・フィルタ・ソート */
.controls {
  display: flex;
  gap: 12px;
  align-items: center;
  margin-bottom: 20px;
  flex-wrap: wrap;
}

.search {
  flex: 1;
  min-width: 120px;
}

/* 共通 input / select */
input[type="text"],
input[type="date"],
select {
  padding: 8px 10px;
  font-size: 0.95rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  padding: 8px 14px;
  font-size: 0.95rem;
  background: #4a90e2;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background: #357abd;
}

/* タスクリスト */
ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.task-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 12px;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  margin-bottom: 8px;
  cursor: grab;
}

/* 完了済み */
.task-item.done .title {
  text-decoration: line-through;
  color: #aaa;
}

/* 期限切れ */
.task-item.overdue {
  border-color: #e74c3c;
  background: #fff5f5;
}

/* タイトル */
.title {
  flex: 1;
  cursor: pointer;
}

/* インライン編集 */
.edit-input {
  flex: 1;
  padding: 4px 8px;
  font-size: 0.95rem;
  border: 1px solid #4a90e2;
  border-radius: 4px;
}

/* 期限 */
.due-date {
  font-size: 0.8rem;
  color: #888;
  white-space: nowrap;
}

/* 優先度バッジ */
.badge {
  font-size: 0.75rem;
  padding: 2px 6px;
  border-radius: 4px;
  font-weight: bold;
  white-space: nowrap;
}

.priority-high {
  background: #fdecea;
  color: #c0392b;
}

.priority-medium {
  background: #fef9e7;
  color: #d68910;
}

.priority-low {
  background: #eafaf1;
  color: #1e8449;
}

/* 削除ボタン */
.remove-btn {
  background: #e74c3c;
  padding: 4px 10px;
  font-size: 0.8rem;
}

.remove-btn:hover {
  background: #c0392b;
}

.empty {
  color: #999;
  font-size: 0.9rem;
}
</style>
