<script>
import ResourceForm from '@/components/ResourceForm.vue';
import DialogModal from '@/components/DialogModal.vue';

export default {
  name: 'ResourceCard',
  components: {
    ResourceForm,
    DialogModal,
  },
  props: {
    resource: {
      type: Object,
      required: true,
    },
  },
  emits: ['update:resource', 'delete:resource'],
  data() {
    return {
      showDetail: false,
      isLoading: false,
      apiError: false,
      errorMessage: '',
      cardResource: { ...this.resource },
      isSubmitting: false,
    };
  },
  methods: {
    handleSave(updatedResource) {
      this.cardResource = { ...updatedResource };
      this.$emit('update:resource', updatedResource);
      this.showDetail = false;
    },
    handleDelete(resourceId) {
      this.$emit('delete:resource', resourceId);
      this.showDetail = false;
    },
    // Fetch a single resource by its ID from the server
    async fetchResourceById(resourceId) {
      try{
        this.isLoading = true;    
        const response = await fetch(`http://localhost:3000/resources/${resourceId}`);
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        const resource = await response.json();
        return {
          ...resource
        };
      } catch (error) {
        this.errorMessage = 'Failed to fetch resource by ID';
        this.apiError = true;
        this.isLoading = false;
        console.error('Failed to fetch resource by ID, check the server, check your code or go to gym, I really don\'t care, anyway, this is the error: ', error);
      } finally {
        this.isLoading = false;
      }
    },
    loadResource(resourceId) {
      this.showDetail = false;
      this.apiError = false;
      this.fetchResourceById(resourceId).then(resource => {
        if (resource) {
          this.cardResource = resource;
          this.showDetail = true;
        }
      });
    }
  },
};
</script>

<template>
  <!-- Let's show loading, error, or the resource card 
       resource card css class will be give some style
       if the server is not very fast isLoading will tell the user that is loading the resource -->
  <div v-if="isLoading" class="resource-card__status" role="status">
    <p class="resource-card__status-message">Loading resource...</p>
  </div>
  <div v-else-if="apiError" class="resource-card__status" role="alert">
    <p class="resource-card__status-message resource-card__status-message--error">
      {{ errorMessage }}
    </p>
    <div class="resource-card__status-actions">
      <button type="button" class="button" @click="loadResource(cardResource.id)">Retry</button>
      <button type="button" class="button button--secondary" @click="apiError = false">
        Back to list
      </button>
    </div>
  </div>
  <div v-else class="card"  @click="loadResource(cardResource.id)">
    <img :src="cardResource.image" :alt="cardResource.title" class="card__image" />
    <div class="card__content">
      <div class="card__header">
        <p class="card__title line-clamp-1">{{ cardResource.title }}</p>
      </div>
      <p class="card__description line-clamp-3">{{ cardResource.description }}</p>
      <div class="card__progress">
        <div class="card__progress-bar" :style="{ width: `${cardResource.progress}%` }"></div>
      </div>
      <div class="card__footer">
        <ul class="card__badges">
          <li class="card__badge has-background-blue has-text-white">{{ cardResource.type }}</li>
          <li v-for="tag in cardResource.tags" :key="tag" class="card__badge has-background-grey has-text-dark">
            {{ tag }}
          </li>
        </ul>
        <span class="card__badge has-background-grey has-text-dark">{{ cardResource.progress }}%</span>
      </div>
    </div>
  </div>
  <DialogModal v-if="showDetail" @close="!isSubmitting && (showDetail = false)">
    <template #header>
      {{ cardResource.title }}
    </template>
    <template #default>
      <ResourceForm :resource="cardResource" @save:resource="handleSave" @delete:resource="handleDelete"  @submitting="isSubmitting = $event"/>
    </template>
  </DialogModal>
</template>

<style scoped>

/* Let's apply some dignity to the loading and error messages */
.resource-card__status {
  display: flex;
  min-height: 148px;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 24px;
  color: var(--text-dark);
  text-align: center;
  background-color: var(--white);
  border: 1px solid var(--surface-accent-strong);
  border-radius: 10px;
  box-shadow: 0 3px 12px var(--shadow);
}

.resource-card__status-message {
  margin: 0;
  color: var(--text-muted);
}

.resource-card__status-message--error {
  color: var(--color-danger);
  font-weight: 600;
}

.resource-card__status-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
}

/* Card: clickable card with image on the left and content on the right */
.card {
  display: grid;
  grid-template-columns: 112px minmax(0, 1fr);
  background-color: var(--white);
  border: 1px solid var(--white);
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 3px 12px var(--shadow);
  transition: transform 0.2s, border-color 0.2s, box-shadow 0.2s;
  cursor: pointer;
  min-height: 148px;
}

.card:hover {
  transform: translateY(-4px);
  border-color: var(--primary);
  box-shadow: 0 8px 20px var(--shadow);
}

/* Card side image */
.card__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center;
  background: var(--white);
}

/* Content column: header, description, progress and footer */
.card__content {
  padding: 18px 20px;
  display: grid;
  grid-template-rows: auto 1fr auto auto;
  gap: 8px;
  height: 100%;
}

/* Header row with the title */
.card__header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.card__title {
  font-size: 17px;
  font-weight: bold;
  color: var(--text-dark);
}

/* Truncated description (uses global line-clamp-* utility) */
.card__description {
  color: var(--text-muted);
  font-size: 14px;
  line-height: 1.5;
}

/* Progress track */
.card__progress {
  width: 100%;
  height: 7px;
  background-color: var(--white);
  border-radius: 4px;
  overflow: hidden;
}

/* Bar fill; width is set inline via style */
.card__progress-bar {
  height: 100%;
  background-color: var(--primary);
  transition: width 0.3s ease;
}

/* Footer: badge list on the left and progress % on the right */
.card__footer {
  display: flex;
  flex-direction: row;
  justify-content: space-between;
  align-items: center;
}

/* Badge group (ul with type + tags) */
.card__badges {
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 6px;
  list-style: none;
  padding: 0;
  margin: 0;
}

/* Single badge; color via global has-background-* / has-text-* utilities */
.card__badge {
  padding: 3px 8px;
  border-radius: 999px;
  font-size: 12px;
  line-height: 1.2;
  font-weight: bold;
  max-height: 20px;
  text-transform: capitalize;
}

@media (max-width: 560px) {
  .card {
    grid-template-columns: 80px minmax(0, 1fr);
    min-height: 132px;
  }

  .card__content {
    padding: 14px;
  }

  .card__description {
    -webkit-line-clamp: 2;
  }
}
</style>
