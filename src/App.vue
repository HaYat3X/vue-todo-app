<script setup lang="ts">
import { ref } from "vue";

// 入力欄の文字をリアルタイムで保持
const newTask = ref("");

// 登録済みタスクの一覧
const tasks = ref<string[]>([]);

/**
 * タスクを登録するイベント
 */
const addTask = () => {
  // 空白のみの入力は無視
  if (newTask.value.trim() === "") return;
  tasks.value.push(newTask.value.trim());

  // 登録後に入力欄をリセット
  newTask.value = "";
};
</script>

<template>
  <div class="app">
    
    <h1>Todo リスト</h1>

    <div class="input-area">
      <!-- v-model で newTask と双方向バインド -->
      <input
        v-model="newTask"
        type="text"
        placeholder="タスクを入力..."
        @keyup.enter="addTask"
      />
      <button @click="addTask">追加</button>
    </div>

    <!-- tasks が1件以上あるときだけリストを表示 -->
    <ul v-if="tasks.length > 0">
      <!-- index をキーに使って各タスクを描画 -->
      <li v-for="(task, index) in tasks" :key="index">
        {{ task }}
      </li>
    </ul>

    <p v-else class="empty">タスクがまだありません。</p>
  </div>
</template>

<style scoped>
body {
  font-family: sans-serif;
  background: #f5f5f5;
  margin: 0;
}

.app {
  max-width: 480px;
  margin: 40px auto;
  padding: 0 16px;
}

h1 {
  font-size: 1.5rem;
  margin-bottom: 24px;
}

.input-area {
  display: flex;
  gap: 8px;
  margin-bottom: 24px;
}

input[type="text"] {
  flex: 1;
  padding: 8px 12px;
  font-size: 1rem;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  padding: 8px 16px;
  font-size: 1rem;
  background: #4a90e2;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background: #357abd;
}

ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

li {
  padding: 12px 16px;
  background: white;
  border-radius: 4px;
  margin-bottom: 8px;
  border: 1px solid #e0e0e0;
}

.empty {
  color: #999;
  font-size: 0.9rem;
}
</style>
