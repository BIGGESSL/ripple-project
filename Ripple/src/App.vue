<template>
  <div id="app">
    <header class="text-white py-4 mb-5">
      <div class="container">
        <div class="row align-items-center">
          <div class="col-md-8">
            <h1 class="mb-2">Ripple</h1>
            <p class="mb-0 opacity-75" style="font-size: 1.1rem;">Открывайте интересное каждый день</p>
          </div>
          <div class="col-md-4 text-md-end d-none d-md-block">
            <div class="badge bg-white text-primary" style="font-size: 1rem; padding: 0.5rem 1rem;">
              ✨ Прототип 2026
            </div>
          </div>
        </div>
      </div>
    </header>

    <main class="container">
      <StatsPanel :articles="filteredArticles" />

      <SearchForm 
        @search="handleSearch"
        @category-filter="handleCategoryFilter"
        @add-article="showAddForm = true"
      />

      <ArticleForm 
        :is-visible="showAddForm"
        @article-submitted="addArticle"
        @close="showAddForm = false"
      />

      <div class="row">
        <ArticleCard 
          v-for="article in filteredArticles" 
          :key="article.id"
          :article="article"
          @article-opened="handleArticleOpened"
          @like-toggled="toggleLike"
          @delete-article="deleteArticle" 
        />
      </div>

      <div 
        class="text-center py-5" 
        v-if="filteredArticles.length === 0"
      >
        <div class="mb-4" style="font-size: 5rem; animation: float 3s ease-in-out infinite;">
          📰
        </div>
        <h2 class="text-gradient mb-3" style="font-size: 2rem; font-weight: 800;">
          Пока нет статей
        </h2>
        <p class="text-muted mb-4" style="font-size: 1.1rem; max-width: 500px; margin: 0 auto;">
          Создайте первую статью и начните наполнять свою ленту интересным контентом
        </p>
        <button 
          class="btn btn-primary btn-lg" 
          @click="showAddForm = true"
          style="padding: 1rem 2.5rem; font-size: 1.1rem;"
        >
          ✨ Создать первую статью
        </button>
      </div>

      <div class="row mt-5" v-if="filteredArticles.length > 0">
        <div class="col-12 text-center">
          <div class="card d-inline-block" style="background: var(--glass-bg); backdrop-filter: blur(10px);">
            <div class="card-body py-3 px-4">
              <p class="mb-0" style="font-weight: 600; color: #4a5568;">
                📊 Показано <span class="text-gradient">{{ filteredArticles.length }}</span> 
                из <strong>{{ articles.length }}</strong> статей
              </p>
            </div>
          </div>
        </div>
      </div>
    </main>

    <footer class="py-5 mt-5">
      <div class="container text-center">
        <div class="mb-3" style="font-size: 2rem;">🌊</div>
        <h4 class="mb-2" style="font-weight: 700;">Ripple</h4>
        <p class="mb-3" style="opacity: 0.8;">Открывайте интересное каждый день</p>
        <p class="mb-0" style="font-size: 0.9rem; opacity: 0.6;">
          © 2026 Ripple Project. Создано с ❤️ на Vue.js + Bootstrap
        </p>
      </div>
    </footer>
  </div>
</template>

<script lang="ts">
import { defineComponent } from 'vue'
import ArticleCard from './components/ArticleCard.vue'
import SearchForm from './components/SearchForm.vue'
import ArticleForm from './components/ArticleForm.vue'
import StatsPanel from './components/StatsPanel.vue'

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
  name: 'App',
  components: {
    ArticleCard,
    SearchForm,
    ArticleForm,
    StatsPanel
  },
  data() {
    const savedArticles = localStorage.getItem('ripple_articles');
    const parsedArticles = savedArticles ? JSON.parse(savedArticles) : [];

    let startId = 1;
    if (parsedArticles.length > 0) {
      const maxId = Math.max(...parsedArticles.map((a: Article) => a.id));
      startId = maxId + 1;
    }

    return {
      articles: parsedArticles as Article[],
      searchQuery: '',
      selectedCategory: '',
      showAddForm: false,
      nextId: startId
    }
  },
  watch: {
    articles: {
      handler(newArticles) {
        localStorage.setItem('ripple_articles', JSON.stringify(newArticles));
      },
      deep: true
    }
  },
  computed: {
    filteredArticles(): Article[] {
      let result = this.articles

      if (this.searchQuery) {
        const query = this.searchQuery.toLowerCase()
        result = result.filter(article => 
          article.title.toLowerCase().includes(query) ||
          article.description.toLowerCase().includes(query)
        )
      }

      if (this.selectedCategory) {
        result = result.filter(article => 
          article.category === this.selectedCategory
        )
      }

      return result
    }
  },
  methods: {
    handleSearch(query: string) {
      this.searchQuery = query
    },
    handleCategoryFilter(category: string) {
      this.selectedCategory = category
    },
    addArticle(newArticle: Omit<Article, 'id'>) {
      const article: Article = {
        id: this.nextId++,
        ...newArticle
      }
      this.articles.unshift(article)
      this.showAddForm = false
    },
    toggleLike(articleId: number) {
      const article = this.articles.find(a => a.id === articleId)
      if (article) {
        article.isLiked = !article.isLiked
      }
    },
    handleArticleOpened(articleId: number) {
      const article = this.articles.find(a => a.id === articleId);
      if (article) {
        alert(` Вы открыли статью:\n"${article.title}"\n\n(В полноценном приложении здесь откроется страница статьи)`);
      }
    },
    deleteArticle(articleId: number) {
      this.articles = this.articles.filter(a => a.id !== articleId);
    }
  }
})
</script>

<style>
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-20px); }
}
</style>