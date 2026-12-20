<!-- App.vue Composition API version, using ref and computed for state management
  Also, I removed the use of `this` references to {whatever}.value throughout the code 
  all data() props are now managed using ref and computed.
  and methods are now defined as standalone functions without `this` context.
-->

<script setup>
import { ref, onMounted, computed } from 'vue';
import MainHeader from '@/components/MainHeader.vue';
import FilterBar from '@/components/FilterBar.vue';
import ResourceList from '@/components/ResourceList.vue';
import SearchBox from '@/components/SearchBox.vue';
import DialogModal from '@/components/DialogModal.vue';
import ResourceForm from '@/components/ResourceForm.vue';

function createUUID() {
  return window.crypto.randomUUID();
}

const resources = ref([]);
const isLoading = ref(false);
const filters = ref({
  searchText: '',
  sortBy: 'alphabetical',
  orderBy: 'ascending',
  type: '',
  tag: '',
  minProgress: 0,
});
const isFormVisible = ref(false);
const isSubmitting = ref(false); // Track the submission state of the form
const allTags = computed(() => {
  const tags = resources.value.flatMap((resource) => resource.tags || []);
  return [...new Set(tags)];
});

const resourcesFiltered = computed(() => {
  let filtered = [...resources.value];
  const searchText = (filters.value.searchText || '').toLowerCase();
  const minProgress = Number(filters.value.minProgress || 0);

      if (searchText) {
        filtered = filtered.filter((resource) => {
          const searchableText = [
            resource.title,
            resource.description,
            resource.type,
            ...(resource.tags || []),
          ]
            .filter(Boolean)
            .join(' ')
            .toLowerCase();

          return searchableText.includes(searchText);
        });
      }

      if (filters.value.type) {
        filtered = filtered.filter((resource) => resource.type === filters.value.type);
      }

      if (filters.value.tag) {
        filtered = filtered.filter((resource) => (resource.tags || []).includes(filters.value.tag));
      }

      if (minProgress) {
        filtered = filtered.filter((resource) => Number(resource.progress || 0) >= minProgress);
      }

      const sortBy = filters.value.sortBy;
      const order = filters.value.orderBy;

      filtered.sort((a, b) => {
        let comparison = 0;

        if (sortBy === 'alphabetical') {
          comparison = (a.title || '').localeCompare(b.title || '');
        } else if (sortBy === 'createdAt') {
          comparison = new Date(a.createdAt || 0) - new Date(b.createdAt || 0);
        } else if (sortBy === 'progress') {
          comparison = Number(a.progress || 0) - Number(b.progress || 0);
        }

        return order === 'ascending' ? comparison : -comparison;
      });

      return filtered;
});

function resetFilters() {
  filters.value = {
    searchText: '',
    sortBy: 'alphabetical',
    orderBy: 'ascending',
    type: '',
    tag: '',
    minProgress: 0,
  };
}

function setFormVisible(visible) {
  isFormVisible.value = visible;
}

function addNewResource(resourceData) {
  const now = new Date().toISOString();
  const resource = {
    ...resourceData,
 //   id: createUUID(), we don't need that anymore
    createdAt: resourceData.createdAt || now,
    learningNotes: (resourceData.learningNotes || []).map((note) => ({
      ...note,
      id: note.id || createUUID(),
      createdAt: note.createdAt || now,
    })),
  };

  resources.value = [resource, ...resources.value];
}

async function getAllResources() {
  isLoading.value = true;
  try {
    const response = await fetch('http://localhost:3000/resources');
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    const resourcesData = await response.json();
    resources.value = resourcesData.map((resource) => ({
      ...resource,
      learningNotes: (resource.learningNotes || []).map((note) => ({ ...note })),
    }));
  } catch (error) {
    console.error('Failed to fetch resources, check the server, check your code or go to gym, I really don\'t care, anyway, this is the error: ', error);
  } finally {
    isLoading.value = false;
  }
}

function updateResource(updatedResource) {
      resources.value = resources.value.map((resource) => {
        if (resource.id !== updatedResource.id) {
          return resource;
        }
        return {
          ...resource,
          ...updatedResource,
          id: resource.id,
          learningNotes: (updatedResource.learningNotes || []).map((note) => ({
            ...note,
            id: note.id || createUUID(),
            createdAt: note.createdAt || new Date().toISOString(),
          })),
        };
      });
    }

function deleteResource(resourceId) {
      resources.value = resources.value.filter((resource) => resource.id !== resourceId);
    }

onMounted(() => {
  getAllResources();
});

</script>

<template>
  <MainHeader />
  <main class="main-grid">
    <div class="main-grid__top">
      <SearchBox v-model="filters.searchText" />
      <button @click="resetFilters()" class="button button--secondary">Reset filters</button>
      <button @click="setFormVisible(true)" class="button">New Resource</button>
    </div>
    <FilterBar class="main-grid__filterbar" :tag-options="allTags" v-model="filters" />
    <div v-if="isLoading" class="main-grid__resource-list main-grid__resource-list--loading">
      Loading resources...
    </div>
    <ResourceList v-else class="main-grid__resource-list" :resource-list="resourcesFiltered"
      @delete:resource="deleteResource" @update:resource="updateResource" />
  </main>
  <DialogModal v-if="isFormVisible" @close="!isSubmitting && setFormVisible(false)">
    <template #header>
      New Resource
    </template>
    <template #default>
      <ResourceForm @save:resource="addNewResource($event)"  @submitting="isSubmitting = $event" />
    </template>
  </DialogModal>
</template>

<style scoped>
/* Main layout: centered column holding top bar, filters and list */
.main-grid {
  width: 100;
  max-width: var(--max-window-width);
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding-top: 42px;
  padding-bottom: 56px;
}

/* Top bar: search box + reset and new resource buttons */
.main-grid__top {
  display: grid;
  grid-template-columns: 1fr auto auto;
  gap: 12px;
  align-items: center;
}

/* Full-width filter bar */
.main-grid__filterbar {
  width: 100%;
}

/* Resource list container */
.main-grid__resource-list {
  width: 100%;
}

/* Loading state replacing the list */
.main-grid__resource-list--loading {
  display: grid;
  place-items: center;
  min-height: 200px;
  font-weight: 600;
}

@media (max-width: 720px) {
  .main-grid {
    width: min(100% - 28px, 1180px);
    padding-top: 24px;
  }

  .main-grid__top {
    grid-template-columns: 1fr 1fr;
  }

  .main-grid__top .search-box {
    grid-column: 1 / -1;
  }
}
</style>
