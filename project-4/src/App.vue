<script>
import MainHeader from '@/components/MainHeader.vue';
import FilterBar from '@/components/FilterBar.vue';
import ResourceList from '@/components/ResourceList.vue';
import SearchBox from '@/components/SearchBox.vue';
import DialogModal from '@/components/DialogModal.vue';
import ResourceForm from '@/components/ResourceForm.vue';

function createUUID() {
  return window.crypto.randomUUID();
}

export default {
  name: 'App',
  components: {
    MainHeader,
    FilterBar,
    ResourceList,
    SearchBox,
    DialogModal,
    ResourceForm,
  },
  data() {
    return {
      resources: [],
      isLoading: false,
      filters: {
        searchText: '',
        sortBy: 'alphabetical',
        orderBy: 'ascending',
        type: '',
        tag: '',
        minProgress: 0,
      },
      isFormVisible: false,
      isSubmitting: false, // Track the submission state of the form
    };
  },
  computed: {
    allTags() {
      const tags = this.resources.flatMap((resource) => resource.tags || []);
      return [...new Set(tags)];
    },
    resourcesFiltered() {
      let filtered = [...this.resources];
      const searchText = (this.filters.searchText || '').toLowerCase();
      const minProgress = Number(this.filters.minProgress || 0);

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

      if (this.filters.type) {
        filtered = filtered.filter((resource) => resource.type === this.filters.type);
      }

      if (this.filters.tag) {
        filtered = filtered.filter((resource) => (resource.tags || []).includes(this.filters.tag));
      }

      if (minProgress) {
        filtered = filtered.filter((resource) => Number(resource.progress || 0) >= minProgress);
      }

      const sortBy = this.filters.sortBy;
      const order = this.filters.orderBy;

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
    },
  },
  methods: {

    async getAllResources() {
      this.isLoading = true;
      try {
        const response = await fetch('http://localhost:3000/resources');
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        const resourcesData = await response.json();
        this.resources = resourcesData.map((resource) => ({
          ...resource,
          learningNotes: (resource.learningNotes || []).map((note) => ({ ...note })),
        }));
      } catch (error) {
        console.error('Failed to fetch resources, check the server, check your code or go to gym, I really don\'t care, anyway, this is the error: ', error);
      } finally {
        this.isLoading = false;
      }
    },
    resetFilters() {
      this.filters = {
        searchText: '',
        sortBy: 'alphabetical',
        orderBy: 'ascending',
        type: '',
        tag: '',
        minProgress: 0,
      };
    },
    setFormVisible(visible) {
      this.isFormVisible = visible;
    },
    addNewResource(resourceData) {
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

      this.resources = [resource, ...this.resources];
      this.setFormVisible(false);
    },

    updateResource(updatedResource) {
      this.resources = this.resources.map((resource) => {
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
    },
    deleteResource(resourceId) {
      this.resources = this.resources.filter((resource) => resource.id !== resourceId);
    },
  },
  mounted() {
    this.getAllResources();
  },
};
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
