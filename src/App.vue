<script setup lang="ts">
import LoadFile from './components/LoadFile.vue'
import { ref, onMounted, getCurrentInstance } from 'vue'


const internalInstance = getCurrentInstance()

const duckdb = internalInstance?.appContext.config.globalProperties.$duckdb
console.log(duckdb)

const connection = ref<DuckDBConnection | null>(null)

onMounted(async () => {
  const internalInstance = getCurrentInstance()
  if (!internalInstance) {
    throw new Error('No component instance')
  }
  const duckdb = internalInstance.appContext.config.globalProperties.$duckdb

  
})

</script>

<template>
  <header>
    <img alt="Vue logo" class="logo" src="./assets/logo.svg" width="125" height="125" />

    <div class="wrapper">
      <LoadFile></LoadFile>
    </div>
  </header>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
