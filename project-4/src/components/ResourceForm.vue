<script>
import NoteList from '@/components/NoteList.vue';

export default {
  name: 'ResourceForm',
  components: {
    NoteList,
  },
  props: {
    resource: {
      type: Object,
      default: null,
    },
  },
  emits: ['save:resource', 'delete:resource'],
  data() {
    return {
      resourceForm: {
        ...(this.resource || {}),
        progress: this.resource?.progress ?? 0,
        learningNotes: this.resource?.learningNotes ?? [],
      },
      tagsText: (this.resource?.tags || []).join(', '),
      formError: '',
    };
  },
  computed: {
    isNew() {
      return !this.resource?.id;
    },
  },
  methods: {
    saveResource() {
      const errorMessage = this.validateResource();
      if (errorMessage) {
        this.formError = errorMessage;
        return;
      }

      this.formError = '';

      const payload = {
        ...this.resourceForm,
        tags: this.tagsText
          .split(',')
          .map((tag) => tag.trim())
          .filter(Boolean),
        progress: Number(this.resourceForm.progress),
      };

      payload.learningNotes = this.resourceForm.learningNotes.map((note) => ({
        ...note,
        content: note.content,
      }));

      this.$emit('save:resource', payload);
    },
    addNote(content) {
      this.resourceForm.learningNotes.push({ content });
    },
    deleteNote(noteId) {
      this.resourceForm.learningNotes = this.resourceForm.learningNotes.filter((note) => note.id !== noteId);
    },
    deleteResource() {
      this.$emit('delete:resource', this.resource.id);
    },
    validateResource() {
      const errors = [];
      const title = (this.resourceForm.title || '').trim();
      const image = (this.resourceForm.image || '').trim();
      const description = (this.resourceForm.description || '').trim();
      const type = (this.resourceForm.type || '').trim();
      const url = (this.resourceForm.url || '').trim();

      if (!title) errors.push('title');
      if (!image || !this.isValidUrl(image)) errors.push('image url');
      if (!description) errors.push('description');
      if (!type) errors.push('type');
      if (!url || !this.isValidUrl(url)) errors.push('resource url');

      if (errors.length === 0) return '';
      return `Check required fields and format: ${errors.join(', ')}.`;
    },
    isValidUrl(value) {
      try {
        const url = new URL(value);
        return url.protocol === 'http:' || url.protocol === 'https:';
      } catch {
        return false;
      }
    },
  },
};
</script>

<template>
  <div class="resource-form">
    <img :src="resourceForm.image" :alt="resourceForm.title" class="resource-form__image" />
    <form @submit.prevent="saveResource" class="resource-form__container">
      <div class="resource-form__group">
        <label for="title" class="resource-form__label">Title</label>
        <input id="title" v-model="resourceForm.title" type="text" class="resource-form__input"
          placeholder="Enter the resource title" />
      </div>

      <div class="resource-form__group">
        <label for="image" class="resource-form__label">Image URL</label>
        <input id="image" v-model="resourceForm.image" type="url" class="resource-form__input"
          placeholder="https://..." />
      </div>

      <div class="resource-form__group resource-form__group--full">
        <label for="description" class="resource-form__label">Description</label>
        <textarea id="description" v-model="resourceForm.description" class="resource-form__textarea"
          placeholder="Enter a brief description" rows="4"></textarea>
      </div>

      <div class="resource-form__group">
        <label for="type" class="resource-form__label">Type</label>
        <select id="type" v-model="resourceForm.type" class="resource-form__input">
          <option value="">Select a type</option>
          <option value="video">Video</option>
          <option value="article">Article</option>
          <option value="course">Course</option>
          <option value="book">Book</option>
          <option value="documentation">Documentation</option>
        </select>
      </div>

      <div class="resource-form__group">
        <label for="tags" class="resource-form__label">Tags</label>
        <input id="tags" v-model="tagsText" type="text" class="resource-form__input"
          placeholder="e.g. vue, frontend, testing" />
      </div>

      <div class="resource-form__group resource-form__group--full">
        <label for="url" class="resource-form__label">Resource URL</label>
        <input id="url" v-model="resourceForm.url" type="url" class="resource-form__input" placeholder="https://..." />
      </div>

      <div class="resource-form__group resource-form__group--full">
        <label for="progress" class="resource-form__label">Progress: {{ resourceForm.progress }}%</label>
        <input id="progress" v-model.number="resourceForm.progress" type="range" min="0" max="100" step="1"
          class="resource-form__input" />
      </div>

      <div class="resource-form__group resource-form__group--full">
        <label class="resource-form__label">Notes</label>
        <NoteList :notes="resourceForm.learningNotes" @add:note="addNote" @delete:note="deleteNote" />
      </div>

      <div class="resource-form__actions">
        <button type="submit" class="button">Save</button>
        <button v-if="!isNew" type="button" class="button resource-form__btn--cancel" @click="deleteResource()">
          Delete
        </button>
      </div>
    </form>
    <p v-if="formError" class="resource-form__error">{{ formError }}</p>
  </div>
</template>

<style scoped>
/* Resource form: image on top and form in a 2-column grid */
.resource-form {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 20px 0 0;
  background: var(--white);
  border-radius: 8px;
  width: 100%;
}

/* Resource header image */
.resource-form__image {
  width: 100%;
  max-height: 150px;
  object-fit: cover;
  border-radius: 6px;
  border: 1px solid var(--white);
}

/* Form grid holding the fields */
.resource-form__container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

/* Field: label + control */
.resource-form__group {
  display: flex;
  flex-direction: column;
  gap: 4px;
  /* Field spanning both columns */
}

.resource-form__group--full {
  grid-column: 1 / -1;
}

.resource-form__label {
  font-weight: 600;
  font-size: 0.75rem;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0;
}

.resource-form__input,
.resource-form__textarea {
  padding: 9px 10px;
  background-color: var(--white);
  border: 1px solid var(--text-muted);
  border-radius: 6px;
  color: var(--text-dark);
  font-family: var(--font-family);
  font-size: 0.85rem;
  transition: all 0.3s ease;
  outline: none;
}

.resource-form__input:focus,
.resource-form__textarea:focus {
  border-color: var(--primary);
  background-color: var(--white);
  box-shadow: 0 0 0 3px var(--shadow);
}

.resource-form__input::placeholder,
.resource-form__textarea::placeholder {
  color: var(--text-muted);
  font-size: 0.8rem;
}

.resource-form__textarea {
  resize: vertical;
  min-height: 40px;
}

/* Actions row: save / delete */
.resource-form__actions {
  grid-column: 1 / -1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  margin-top: 8px;
}

/* Delete button (modifier on the global button) */
.resource-form__btn--cancel {
  background-color: var(--color-danger);
}

/* Validation error message */
.resource-form__error {
  color: var(--color-danger);
  font-weight: 600;
  font-size: 0.85rem;
}

@media (max-width: 560px) {
  .resource-form__container {
    grid-template-columns: 1fr;
  }

  .resource-form__group--full {
    grid-column: auto;
  }
}
</style>
