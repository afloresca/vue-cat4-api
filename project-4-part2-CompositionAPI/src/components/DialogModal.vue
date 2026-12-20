<script setup>
 defineEmits(['close']);  
 /*we need to declare this because although we are not using event functions, because, if we don't, 
   Vue will warn us with; "..were passed to component but could not be automatically inherited because component renders fragment or text root nodes. If the listener is intended to be a component custom event listener only, declare it using the "emits" optio"
  This is because we are using a Teleport to the document body.
*/
</script>

<template>
  <teleport to="body">
    <div class="modal" @click.self="$emit('close')">
      <div class="modal__content">
        <header class="modal__header">
          <slot name="header"></slot>
          <button class="modal__close" @click="$emit('close')">×</button>
        </header>
        <main class="modal__body">
          <slot name="default"></slot>
        </main>
      </div>
    </div>
  </teleport>
</template>

<style scoped>
/* Modal: full-screen layer that wraps the whole dialog */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  padding: 24px;
  background: var(--shadow);
  backdrop-filter: blur(8px);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* Dialog box centered inside the layer */
.modal__content {
  background: var(--white);
  border: 1px solid var(--white);
  border-radius: 12px;
  box-shadow: 0 8px 32px var(--shadow);
  min-width: 320px;
  width: min(980px, 90vw);
  max-width: 90vw;
  max-height: 90vh;
  position: relative;
  display: flex;
  flex-direction: column;
}

/* Header: title (slot) + close button */
.modal__header {
  background: var(--white);
  border-bottom: 1px solid var(--white);
  border-radius: 12px 12px 0 0;
  padding: 20px 24px 16px 24px;
  box-shadow: 0 2px 8px var(--shadow);
  font-size: 1.3rem;
  font-weight: 600;
  color: var(--text-dark);
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: relative;
}

/* Close button, positioned at the header corner */
.modal__close {
  position: absolute;
  top: 12px;
  right: 16px;
  background: none;
  border: none;
  font-size: 2rem;
  color: var(--text-muted);
  cursor: pointer;
  z-index: 1;
  transition: color 0.2s;
}

.modal__close:hover {
  color: var(--primary);
}

/* Scrollable dialog body (default slot) */
.modal__body {
  padding: 0px 24px 24px 24px;
  overflow-y: auto;
}
</style>
