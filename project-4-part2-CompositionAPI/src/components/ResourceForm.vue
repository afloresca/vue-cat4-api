<script setup>
import { ref, computed } from 'vue';
import NoteList from '@/components/NoteList.vue';

const props = defineProps({
  resource: {
    type: Object,
    default: null,
  },
});

const emit = defineEmits(['save:resource', 'delete:resource', 'submitting']);
const resourceForm = ref({
  ...(props.resource || {}),
  progress: props.resource?.progress ?? 0,
  learningNotes: [...(props.resource?.learningNotes ?? [])], //cloning learning notes
});

const tagsText = ref((props.resource?.tags || []).join(', '));
const formError = ref('');
const isSubmitting = ref(false);
const isNew = computed(() => !props.resource?.id);

function setSubmitting(submitting) {
  isSubmitting.value = submitting;
  emit('submitting', submitting);
};

async function createOrUpdateServerResource(resource) {
  if (!isNew.value) {
    return updateServerResource(resource);
  } else {
    return createServerResource(resource);
  } 
};

async function deleteServerResource(resourceId) {
  let errorOccurred = false;
  try {
    setSubmitting(true);
    const response = await fetch(`http://localhost:3000/resources/${resourceId}`, {
      method: 'DELETE',
    });
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
  } catch (error) {
    console.error('Failed to delete resource on server: ', error);
    errorOccurred = true;
  }
  setSubmitting(false);
  return !errorOccurred;
}
async function createServerResource(resource) {
  try {
    setSubmitting(true);
    const response = await fetch(`http://localhost:3000/resources`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(resource),
    });
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    const data = await response.json();
    return data;
  } catch (error) {
    console.error('Failed to create resource on server: ', error);
    return {};
  } finally {
    setSubmitting(false);
  }
}
async function updateServerResource(resource) {
  try {
    setSubmitting(true);
    // await delay(5000); //Simulate a delay for testing
    const response = await fetch(`http://localhost:3000/resources/${resource.id}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(resource),
    });
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    const data = await response.json();
    return data;

  } catch (error) {
    console.error('Failed to update resource on server: ', error);
    return {};
  } finally {
    setSubmitting(false);
  }
};

function saveResource() {
  const errorMessage = validateResource();
  if (errorMessage) {
    formError.value = errorMessage;
    return;
  }

  formError.value = '';
  const payload = {
    ...resourceForm.value,
    tags: tagsText.value
      .split(',')
      .map((tag) => tag.trim())
      .filter(Boolean),
    progress: Number(resourceForm.value.progress),
  };

  payload.learningNotes = resourceForm.value.learningNotes.map((note) => ({
    ...note,
    content: note.content,
  }));

  //now let's insert or update the resource on the server if it has an ID
  createOrUpdateServerResource(payload)
    .then(data => {
      if (data && data.id) {
            emit('save:resource', data);
      } else {
        formError.value = 'Failed to insert/update resource on server.';
        return;
      }
    });
};
function addNote(content) {
  resourceForm.value.learningNotes.push({ content });
};
function deleteNote(noteId) {
  resourceForm.value.learningNotes = resourceForm.value.learningNotes.filter((note) => note.id !== noteId);
};
function deleteResource() {
  if (!isNew.value){
    deleteServerResource(props.resource.id)
    .then(success => {
      if (success) {
          emit('delete:resource', props.resource.id);     // Resource deleted successfully, no action needed
      } else {
        formError.value = 'Failed to delete resource on server.';
        return;
      }
    });
  }
};
function validateResource() {
  const errors = [];
  const title = (resourceForm.value.title || '').trim();
  const image = (resourceForm.value.image || '').trim();
  const description = (resourceForm.value.description || '').trim();
  const type = (resourceForm.value.type || '').trim();
  const url = (resourceForm.value.url || '').trim();

  if (!title) errors.push('title');
  if (!image || !isValidUrl(image)) errors.push('image url');
  if (!description) errors.push('description');
  if (!type) errors.push('type');
  if (!url || !isValidUrl(url)) errors.push('resource url');

  if (errors.length === 0) return '';
  return `Check required fields and format: ${errors.join(', ')}.`;
};

function isValidUrl(value) {
  try {
    const url = new URL(value);
    return url.protocol === 'http:' || url.protocol === 'https:';
  } catch {
    return false;
  }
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
        <button type="submit" class="button" :disabled="isSubmitting">Save</button>
        <button v-if="!isNew" type="button" class="button resource-form__btn--cancel" @click="deleteResource()" :disabled="isSubmitting">
          Delete
        </button>
      </div>
    </form>
    <p v-if="formError" class="resource-form__error">{{ formError }}</p>
    <!--CSS for loading animation based on #7 Loading from https://dev.to/webdeasy/25-awesome-loading-animations-where-you-like-to-wait-1b5f?url=https://dev.to/webdeasy/25-awesome-loading-animations-where-you-like-to-wait-1b5f
  credits to "dissimulate" https://codepen.io/dissimulate-->
    <div v-if="isSubmitting" class="loading-overlay" role="status" aria-label="Updating">
      <div id="load" aria-hidden="true">
        <div>G</div>
        <div>N</div>
        <div>I</div>
        <div>T</div>
        <div>A</div>
        <div>D</div>
        <div>P</div>
        <div>U</div>
      </div>
    </div>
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

/* CSS for loading animation based on #7 Loading from https://dev.to/webdeasy/25-awesome-loading-animations-where-you-like-to-wait-1b5f?url=https://dev.to/webdeasy/25-awesome-loading-animations-where-you-like-to-wait-1b5f
  credits to "dissimulate" https://codepen.io/dissimulate */
  
.loading-overlay {
  position: fixed;
  inset: 0;
  z-index: 1001;
  display: grid;
  place-items: center;
  background: rgb(255 255 255 / 75%);
}

#load {
  position: relative;
  width: min(600px, 90vw);
  height: 36px;
}

#load div {
  position:absolute;
  width:20px;
  height:36px;
  opacity:0;
  font-family:Helvetica, Arial, sans-serif;
  animation:move 2s linear infinite;
  -o-animation:move 2s linear infinite;
  -moz-animation:move 2s linear infinite;
  -webkit-animation:move 2s linear infinite;
  transform:rotate(180deg);
  -o-transform:rotate(180deg);
  -moz-transform:rotate(180deg);
  -webkit-transform:rotate(180deg);
  color: var(--color-danger);
}

#load div:nth-child(2) {
  animation-delay:0.2s;
  -o-animation-delay:0.2s;
  -moz-animation-delay:0.2s;
  -webkit-animation-delay:0.2s;
}
#load div:nth-child(3) {
  animation-delay:0.4s;
  -o-animation-delay:0.4s;
  -webkit-animation-delay:0.4s;
  -webkit-animation-delay:0.4s;
}
#load div:nth-child(4) {
  animation-delay:0.6s;
  -o-animation-delay:0.6s;
  -moz-animation-delay:0.6s;
  -webkit-animation-delay:0.6s;
}
#load div:nth-child(5) {
  animation-delay:0.8s;
  -o-animation-delay:0.8s;
  -moz-animation-delay:0.8s;
  -webkit-animation-delay:0.8s;
}
#load div:nth-child(6) {
  animation-delay:1s;
  -o-animation-delay:1s;
  -moz-animation-delay:1s;
  -webkit-animation-delay:1s;
}
#load div:nth-child(7) {
  animation-delay:1.2s;
  -o-animation-delay:1.2s;
  -moz-animation-delay:1.2s;
  -webkit-animation-delay:1.2s;
}
#load div:nth-child(8) {
  animation-delay:1.4s;
  -o-animation-delay:1.4s;
  -moz-animation-delay:1.4s;
  -webkit-animation-delay:1.4s;
}

@keyframes move {
  0% {
    left:0;
    opacity:0;
  }
  35% {
    left: 41%; 
    -moz-transform:rotate(0deg);
    -webkit-transform:rotate(0deg);
    -o-transform:rotate(0deg);
    transform:rotate(0deg);
    opacity:1;
  }
  65% {
    left:59%; 
    -moz-transform:rotate(0deg); 
    -webkit-transform:rotate(0deg); 
    -o-transform:rotate(0deg);
    transform:rotate(0deg); 
    opacity:1;
  }
  100% {
    left:100%; 
    -moz-transform:rotate(-180deg); 
    -webkit-transform:rotate(-180deg); 
    -o-transform:rotate(-180deg); 
    transform:rotate(-180deg);
    opacity:0;
  }
}

@-moz-keyframes move {
  0% {
    left:0; 
    opacity:0;
  }
  35% {
    left:41%; 
    -moz-transform:rotate(0deg); 
    transform:rotate(0deg);
    opacity:1;
  }
  65% {
    left:59%; 
    -moz-transform:rotate(0deg); 
    transform:rotate(0deg);
    opacity:1;
  }
  100% {
    left:100%; 
    -moz-transform:rotate(-180deg); 
    transform:rotate(-180deg);
    opacity:0;
  }
}

@-webkit-keyframes move {
  0% {
    left:0; 
    opacity:0;
  }
  35% {
    left:41%; 
    -webkit-transform:rotate(0deg); 
    transform:rotate(0deg); 
    opacity:1;
  }
  65% {
    left:59%; 
    -webkit-transform:rotate(0deg); 
    transform:rotate(0deg); 
    opacity:1;
  }
  100% {
    left:100%;
    -webkit-transform:rotate(-180deg); 
    transform:rotate(-180deg); 
    opacity:0;
  }
}

@-o-keyframes move {
  0% {
    left:0; 
    opacity:0;
  }
  35% {
    left:41%; 
    -o-transform:rotate(0deg); 
    transform:rotate(0deg); 
    opacity:1;
  }
  65% {
    left:59%; 
    -o-transform:rotate(0deg); 
    transform:rotate(0deg); 
    opacity:1;
  }
  100% {
    left:100%; 
    -o-transform:rotate(-180deg); 
    transform:rotate(-180deg); 
    opacity:0;
  }
}
</style>
