<script setup>
import { ref } from 'vue';
const props = defineProps({
    notes: {
      type: Array,
      required: true,
    },
});

const newNoteContent = ref('');

// Define emits for adding and deleting notes instead of using $emit
//https://vuejs.org/guide/components/events.html
const emit = defineEmits(['add:note', 'delete:note']);
function addNote() {
  const content = newNoteContent.value.trim();
  if (!content) return;

  emit('add:note', content);
  newNoteContent.value = '';
}

function deleteNote(note) {
  emit('delete:note', note.id);
}
</script>

<template>
  <div class="note-list">
    <div class="note-list__input-group">
      <input v-model="newNoteContent" type="text" class="note-list__input" placeholder="Add a note..."
        @keyup.enter="addNote" />
      <button type="button" class="button" @click="addNote">Add note</button>
    </div>

    <ul class="note-list__items">
      <li v-for="note in notes" :key="note.id" class="note-list__item">
        <span class="note-list__content">{{ note.content }}</span>
        <button type="button" class="note-list__delete" @click="deleteNote(note)">×</button>
      </li>
    </ul>
  </div>
</template>

<style scoped>
/* Note list: input + button on top, items below */
.note-list {
  grid-column: 1 / -1;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

/* Add row: input + button */
.note-list__input-group {
  display: flex;
  gap: 8px;
}

.note-list__input {
  flex: 1;
  padding: 9px 10px;
  background-color: var(--white);
  border: 1px solid var(--text-muted);
  border-radius: 6px;
  color: var(--text-dark);
  font-family: var(--font-family);
  font-size: 0.85rem;
  outline: none;
}

.note-list__input:focus {
  border-color: var(--primary);
  background-color: var(--white);
  box-shadow: 0 0 0 3px var(--shadow);
}

/* Scrollable notes container (ul) */
.note-list__items {
  display: flex;
  flex-direction: column;
  gap: 8px;
  max-height: 150px;
  overflow-y: auto;
}

/* Single note (li): text + delete button */
.note-list__item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  padding: 8px 10px;
  background-color: var(--white);
  border: 1px solid var(--surface-accent-strong);
  border-radius: 6px;
}

.note-list__content {
  color: var(--text-dark);
  font-size: 0.85rem;
}

/* × button to delete the note */
.note-list__delete {
  background: none;
  border: none;
  color: var(--color-danger);
  font-size: 1.2rem;
  cursor: pointer;
  line-height: 1;
}
</style>
