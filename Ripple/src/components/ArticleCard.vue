<template>
  <div class="col-12 col-md-6 col-lg-4 mb-4">
    <div class="card h-100 article-card">
      <div class="position-relative">
        <img 
          :src="article.imageUrl" 
          class="card-img-top" 
          :alt="article.title"
          @error="handleImageError"
        >
        <!-- Кнопка удаления -->
        <button 
          class="btn btn-sm btn-danger position-absolute top-0 start-0 m-2 rounded-circle" 
          @click.stop="confirmDelete"
          style="width: 30px; height: 30px; padding: 0; display: flex; align-items: center; justify-content: center;"
          title="Удалить статью"
        >
          ✕
        </button>

        <div class="position-absolute top-0 end-0 m-3">
          <span class="badge bg-primary">{{ getCategoryLabel(article.category) }}</span>
        </div>
      </div>
      <div class="card-body">
        <h5 class="card-title">{{ article.title }}</h5>
        <p class="card-text">{{ article.description }}</p>
        
        <div class="article-meta mb-3">
          <span>⏱ {{ article.readTime }} мин чтения</span>
        </div>

        <button 
          class="btn btn-primary w-100 mb-2" 
          @click="openArticle"
        >
           Читать далее
        </button>
        
        <button 
          class="btn w-100"
          :class="article.isLiked ? 'btn-danger' : 'btn-outline-danger'"
          @click="toggleLike"
        >
          {{ article.isLiked ? '❤️ Понравилось' : '🤍 Like' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent, PropType } from 'vue'

interface Article {
  id: number
  title: string
  description: string
  category: string
  imageUrl: string
  readTime: number
  isLiked: boolean
}

export default defineComponent({
  name: 'ArticleCard',
  props: {
    article: {
      type: Object as PropType<Article>,
      required: true
    }
  },
  methods: {
    getCategoryLabel(category: string): string {
      const labels: Record<string, string> = {
        technology: '💻 Технологии',
        science: ' Наука',
        lifestyle: '🌿 Lifestyle',
        travel: '✈️ Путешествия'
      }
      return labels[category] || category
    },
    handleImageError(event: Event) {
      const img = event.target as HTMLImageElement
      img.src = 'https://picsum.photos/seed/default/600/400'
    },
    openArticle() {
      this.$emit('article-opened', this.article.id)
    },
    toggleLike() {
      this.$emit('like-toggled', this.article.id)
    },
    confirmDelete() {
      if (confirm('Удалить эту статью?')) {
        this.$emit('delete-article', this.article.id)
      }
    }
  }
})
</script>

<style scoped>
.article-card {
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  cursor: pointer;
}

.article-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow: 0 25px 70px rgba(0, 0, 0, 0.25);
}

.card-img-top {
  height: 240px;
  object-fit: cover;
  transition: all 0.4s ease;
}

.article-card:hover .card-img-top {
  transform: scale(1.08);
}

.card-body {
  padding: 1.5rem;
}

.card-title {
  font-size: 1.3rem;
  font-weight: 700;
  margin-bottom: 0.75rem;
  line-height: 1.3;
  color: #1a202c;
}

.card-text {
  color: #4a5568;
  font-size: 0.95rem;
  line-height: 1.6;
  margin-bottom: 1rem;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.article-meta {
  padding-top: 1rem;
  border-top: 2px solid rgba(0, 0, 0, 0.05);
}

.btn {
  border-radius: 12px;
  font-weight: 600;
  padding: 0.75rem;
  transition: all 0.3s ease;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

.btn-danger {
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  border: none;
  color: white;
}

.btn-danger:hover {
  background: linear-gradient(135deg, #f5576c 0%, #f093fb 100%);
}
</style>