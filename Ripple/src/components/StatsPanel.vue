<template>
  <div class="row mb-5">
    <div class="col-12 col-md-4 mb-3" v-if="showStats">
      <div class="card text-white text-center h-100" style="background: var(--primary-gradient);">
        <div class="card-body py-4">
          <div class="mb-2" style="font-size: 2.5rem;">📰</div>
          <h2 class="mb-1" style="font-size: 2.5rem; font-weight: 800;">{{ totalArticles }}</h2>
          <p class="mb-0 opacity-75" style="font-size: 0.9rem; text-transform: uppercase; letter-spacing: 1px;">Статей</p>
        </div>
      </div>
    </div>
    <div class="col-12 col-md-4 mb-3" v-if="showStats">
      <div class="card text-center h-100" style="background: var(--warning-gradient);">
        <div class="card-body py-4">
          <div class="mb-2" style="font-size: 2.5rem;">❤️</div>
          <h2 class="mb-1" style="font-size: 2.5rem; font-weight: 800;">{{ likedArticles }}</h2>
          <p class="mb-0 opacity-75" style="font-size: 0.9rem; text-transform: uppercase; letter-spacing: 1px;">Лайков</p>
        </div>
      </div>
    </div>
    <div class="col-12 col-md-4 mb-3">
      <div class="card text-center h-100" style="background: var(--glass-bg); backdrop-filter: blur(20px); border: 1px solid var(--glass-border);">
        <div class="card-body py-4">
          <button 
            class="btn"
            :class="showStats ? 'btn-secondary' : 'btn-primary'"
            @click="toggleStats"
            style="border-radius: 50px; padding: 0.75rem 1.5rem;"
          >
            {{ showStats ? '🙈 Скрыть' : '📊 Статистика' }}
          </button>
        </div>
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
  name: 'StatsPanel',
  props: {
    articles: {
      type: Array as PropType<Article[]>,
      required: true
    }
  },
  data() {
    return {
      showStats: true
    }
  },
  computed: {
    totalArticles(): number {
      return this.articles.length
    },
    likedArticles(): number {
      return this.articles.filter((article: Article) => article.isLiked).length
    }
  },
  methods: {
    toggleStats() {
      this.showStats = !this.showStats
    }
  }
})
</script>