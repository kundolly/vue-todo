<script setup>
import { reactive, computed, ref } from 'vue';

const inputRef = ref(null);

// 화면요소와 연결할 데이터에 반응성 주입
// 값이 변경되면 템플릿 리렌더링
const data = reactive({
  newItem: '',
  items: [
    { id: 1, text: '할일1', completed: false },
    { id: 2, text: '할일2', completed: true },
    { id: 3, text: '할일3', completed: false },
  ],
});

// computed(): 템플릿에 연결된 데이터가 변경되면 실행
// 리액트 useEffect와 유사
const isComplete = computed(
  () => data.items.filter((item) => item.completed).length,
);

const totalItems = computed(() => data.items.length);

function addItem() {
  if (data.newItem.trim()) {
    // 원본배열에 그냥 넣어도 reactive함수가 복제등을 처리해줌
    data.items.push({
      id: Date.now(),
      text: data.newItem,
      completed: false,
    });
    data.newItem = '';
  }
  inputRef.value.focus();
}

function deleteItem(id) {
  const idx = data.items.findIndex((item) => item.id === id);
  data.items.splice(idx, 1);
}
</script>

<template>
  <div class="app">
    <h1>Simple todo list</h1>
    <div class="todo-count">
      완료: {{ isComplete }} / 할 일: {{ totalItems }}
    </div>
    <div class="todo-add">
      <input
        type="text"
        v-on:keyup.enter="addItem()"
        ref="inputRef"
        placeholder="할 일을 입력하세요"
        v-model="data.newItem" />
      <button type="button" class="add-btn" v-on:click="addItem()">추가</button>
    </div>
    <ul class="todo-list">
      <li
        v-for="item in data.items"
        v-bind:key="item.id"
        v-bind:class="{ completed: item.completed }">
        <label class="checkbox">
          <input type="checkbox" class="blind" v-model="item.completed" />
          {{ item.text }}
        </label>
        <button
          type="button"
          class="delete-btn"
          v-on:click="deleteItem(item.id)">
          삭제
        </button>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.app {
  padding: 30px;
}
.app h1 {
  font-family: 'Pretendard' sans-serif;
  font-size: 30px;
  font-weight: 700;
  margin-bottom: 20px;
  color: var(--gray-600);
}
.todo-count {
  color: var(--gray-600);
  margin-bottom: 10px;
}
.todo-add {
  display: flex;
}
.todo-add input[type='text'] {
  width: 100%;
  border: 1px solid #ddd;
  border-radius: 4px;
  color: var(--gray-600);
}
.todo-add .add-btn {
  width: 50px;
  background: var(--gray-600);
  border: none;
  border-radius: 4px;
  color: #fff;
  flex-shrink: 0;
  margin-left: 10px;
}
.todo-list {
  margin-top: 20px;
}
.todo-list li {
  display: flex;
  gap: 0 10px;
}
.todo-list li + li {
  margin-top: 10px;
}
.todo-list li.completed label {
  text-decoration: line-through;
  color: var(--gray-400);
}
.todo-list .delete-btn {
  width: 50px;
  height: 32px;
  border-radius: 4px;
  color: #b83030;
  background: none;
  border: 1px solid #b83030;
  flex-shrink: 0;
}
.todo-list .checkbox {
  flex-grow: 1;
}
</style>
