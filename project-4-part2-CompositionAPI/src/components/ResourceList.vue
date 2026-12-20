<script setup>
import ResourceCard from '@/components/ResourceCard.vue';

const props = defineProps({
  resourceList: {
    type: Array,
    required: true,
  },
});

</script>

<template>
  <ul class="resource-list">
    <!-- remember props is an object, so we access resourceList via props.resourceList -->
    <li v-for="resource in props.resourceList" :key="resource.id">
      <ResourceCard :resource="resource" @update:resource="$emit('update:resource', $event)"
        @delete:resource="$emit('delete:resource', $event)" />
    </li>
  </ul>
</template>

<style scoped>
/* Resource list: ul in a single-column grid; each li holds a card */
.resource-list {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: 14px;
  padding: 0;
  margin: 0;
}
</style>
