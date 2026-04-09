<template>
  <div>
    <button type="button">Load parquet file</button>
    <input type="file" />
  </div>
</template>

<script>
import { ref, onMounted, getCurrentInstance } from 'vue'

const internalInstance = getCurrentInstance()
const duckdb = internalInstance?.appContext.config.globalProperties.$duckdb

export default {
  name: 'loadFile',
    
  mounted(){
    const internalInstance = getCurrentInstance()
    if (!internalInstance) {
      throw new Error('No component instance')
    }
    
    
    try {
      this.load()
      console.log('DuckDB connected', connection.value)
    } catch (error) {
      console.error('DuckDB connection error:', error)
    }
    },
    methods: {
      async load(){
        const duckdb = internalInstance.appContext.config.globalProperties.$duckdb
        const conn = await duckdb.connect()
      }
    }
}
</script>

<style>

</style>