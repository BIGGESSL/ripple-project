<template>
  <div class="row mb-5" v-if="isVisible">
    <div class="col-12">
      <div class="card" style="background: var(--glass-bg); backdrop-filter: blur(20px); border: 1px solid var(--glass-border); animation: slideDown 0.4s ease-out;">
        <div class="card-header" style="background: var(--primary-gradient); color: white; border-radius: 20px 20px 0 0 !important; padding: 1.5rem;">
          <div class="d-flex align-items-center">
            <span style="font-size: 1.5rem; margin-right: 0.75rem;">📝</span>
            <h5 class="mb-0" style="font-weight: 700;">Создать новую статью</h5>
          </div>
        </div>
        <div class="card-body p-4">
          <form @submit.prevent="submitArticle">
            <div class="row g-4">
              <div class="col-md-6">
                <label class="form-label">📌 Название</label>
                <input 
                  type="text" 
                  class="form-control" 
                  v-model="newArticle.title"
                  placeholder="Например: 10 секретов продуктивности"
                  required
                >
              </div>
              <div class="col-md-6">
                <label class="form-label">🏷 Категория</label>
                <select 
                  class="form-select" 
                  v-model="newArticle.category"
                  required
                >
                  <option value="" disabled>Выберите категорию</option>
                  <option value="technology">💻 Технологии</option>
                  <option value="science">🔬 Наука</option>
                  <option value="lifestyle">🌿 Образ жизни</option>
                  <option value="travel">✈️ Путешествия</option>
                </select>
              </div>
              <div class="col-12">
                <label class="form-label">📝 Описание</label>
                <textarea 
                  class="form-control" 
                  rows="4"
                  v-model="newArticle.description"
                  placeholder="Расскажите о чём ваша статья..."
                  required
                ></textarea>
              </div>
              <div class="col-md-8">
                <label class="form-label">🖼 URL изображения</label>
                <input 
                  type="url" 
                  class="form-control" 
                  v-model="newArticle.imageUrl"
                  placeholder="https://example.com/photo.jpg"
                  required
                >
                <div class="form-text mt-2">
                  💡 Совет: используйте <a href="https://picsum.photos" target="_blank">picsum.photos</a> для тестовых изображений
                </div>
              </div>
              <div class="col-md-4">
                <label class="form-label">⏱ Время чтения (мин)</label>
                <input 
                  type="number" 
                  class="form-control" 
                  v-model.number="newArticle.readTime"
                  min="1"
                  max="60"
                  placeholder="5"
                  required
                >
              </div>
              <div class="col-12">
                <div class="d-flex gap-3">
                  <button type="submit" class="btn btn-primary" style="padding: 0.75rem 2rem;">
                    💾 Опубликовать
                  </button>
                  <button 
                    type="button" 
                    class="btn btn-secondary"
                    @click="closeForm"
                    style="padding: 0.75rem 2rem;"
                  >
                    ✕ Отмена
                  </button>
                </div>
              </div>
            </div>
          </form>
        </div>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'

interface NewArticle {
  title: string
  description: string
  category: string
  imageUrl: string
  readTime: number
  isLiked: boolean
}

export default defineComponent({
  name: 'ArticleForm',
  props: {
    isVisible: {
      type: Boolean,
      default: false
    }
  },
  data() {
    return {
      newArticle: {
        title: '',
        description: '',
        category: '',
        imageUrl: '',
        readTime: 5,
        isLiked: false
      } as NewArticle
    }
  },
  methods: {
    submitArticle() {
      this.$emit('article-submitted', { ...this.newArticle })
      this.resetForm()
    },
    resetForm() {
      this.newArticle = {
        title: '',
        description: '',
        category: '',
        imageUrl: '',
        readTime: 5,
        isLiked: false
      }
    },
    closeForm() {
      this.$emit('close')
    }
  }
})
</script>

<style scoped>
@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>