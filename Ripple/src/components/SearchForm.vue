<template>
  <div class="row mb-4">
    <div class="col-12">
      <div class="card bg-light">
        <div class="card-body">
          <div class="row g-3">
            <div class="col-md-6">
              <input 
                type="text" 
                class="form-control" 
                placeholder="Поиск статей..."
                v-model="searchQuery"
                @input="handleSearch"
              >
            </div>
            <div class="col-md-4">
              <select 
                class="form-select" 
                v-model="selectedCategory"
                @change="handleCategoryChange"
              >
                <option value="">Все категории</option>
                <option value="technology">Технологии</option>
                <option value="science">Наука</option>
                <option value="lifestyle">Образ жизни</option>
                <option value="travel">Путешествия</option>
              </select>
            </div>
            <div class="col-md-2">
              <button 
                class="btn btn-success w-100" 
                @click="addNewArticle"
              >
                + Добавить
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

export default defineComponent({
  name: 'SearchForm',
  data() {
    return {
      searchQuery: '',
      selectedCategory: ''
    }
  },
  methods: {
    handleSearch() {
      this.$emit('search', this.searchQuery)
    },
    handleCategoryChange() {
      this.$emit('category-filter', this.selectedCategory)
    },
    addNewArticle() {
      this.$emit('add-article')
    }
  }
})
</script>