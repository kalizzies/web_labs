<script setup lang="ts">
import { ref } from 'vue'
import axios from 'axios'
import type { Article, Post } from './types'

const articles = ref<Article[]>([])
const posts = ref<Post[]>([])

const title = ref('')
const content = ref('')

const selectedArticle = ref<Article | null>(null)
const selectedPost = ref<Post | null>(null)

const loading = ref(false)
const error = ref('')

function addArticle() {
  if (!title.value.trim() || !content.value.trim()) {
    return
  }

  const newArticle: Article = {
    id: Date.now(),
    title: title.value.trim(),
    content: content.value.trim()
  }

  articles.value.push(newArticle)

  title.value = ''
  content.value = ''
}

function openArticle(article: Article) {
  selectedArticle.value = article
  selectedPost.value = null
}

function openPost(post: Post) {
  selectedPost.value = post
  selectedArticle.value = null
}

async function loadPosts() {
  loading.value = true
  error.value = ''

  try {
    const response = await axios.get<Post[]>(
      'https://jsonplaceholder.typicode.com/posts'
    )

    posts.value = response.data
  } catch {
    error.value = 'Не удалось загрузить публикации. Попробуйте еще раз.'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <header>
    <h1>Моя вики</h1>
  </header>

  <main>
    <section>
      <h2>Добавить статью</h2>

      <form @submit.prevent="addArticle">
        <label for="article-title">Название статьи</label>
        <input
          id="article-title"
          v-model="title"
          type="text"
          placeholder="Название статьи"
          required
        />

        <label for="article-content">Содержание статьи</label>
        <textarea
          id="article-content"
          v-model="content"
          placeholder="Содержание статьи"
          required
        ></textarea>

        <button type="submit">
          Добавить статью
        </button>
      </form>
    </section>

    <section>
      <h2>Мои статьи</h2>

      <p v-if="articles.length === 0">
        Пока нет добавленных статей.
      </p>

      <template v-if="!selectedArticle">
        <ul>
          <li v-for="article in articles" :key="article.id">
            <article>
              <h3>{{ article.title }}</h3>
              <p>{{ article.content }}</p>

              <button @click="openArticle(article)">
                Подробнее
              </button>
            </article>
          </li>
        </ul>
      </template>

      <article v-else>
        <button @click="selectedArticle = null">
          Назад к моим статьям
        </button>

        <h3>{{ selectedArticle.title }}</h3>
        <p>{{ selectedArticle.content }}</p>
      </article>
    </section>

    <section>
      <h2>Публикации</h2>

      <button @click="loadPosts" :disabled="loading">
        {{ loading ? 'Загрузка...' : 'Загрузить публикации' }}
      </button>

      <p v-if="error">
        {{ error }}
      </p>

      <template v-if="!selectedPost">
        <ul>
          <li v-for="post in posts" :key="post.id">
            <article>
              <h3>{{ post.title }}</h3>
              <p>{{ post.body }}</p>

              <button @click="openPost(post)">
                Подробнее
              </button>
            </article>
          </li>
        </ul>
      </template>

      <article v-else>
        <button @click="selectedPost = null">
          Назад к публикациям
        </button>

        <h3>{{ selectedPost.title }}</h3>
        <p>{{ selectedPost.body }}</p>
      </article>
    </section>
  </main>
</template>
