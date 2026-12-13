<script setup lang="ts">
import { ref, onMounted } from 'vue'

interface Book {
  id?: number
  title: string
  author: string
  genre: string
  currentPage: number
  totalPages: number
  status: string
}

const API_URL = 'https://backend-tspr.onrender.com/PagePilot'
const books = ref<Book[]>([])

const newBook = ref<Book>({
  title: '',
  author: '',
  genre: '',
  currentPage: 0,
  totalPages: 100,
  status: 'ungelesen'
})

onMounted(async () => {
  const response = await fetch(API_URL)
  if (response.ok) {
    books.value = await response.json()
  }
})

async function addBook() {
  const response = await fetch(API_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(newBook.value)
  })

  if (response.ok) {
    const savedBook: Book = await response.json()
    books.value.push(savedBook)

    newBook.value = {
      title: '',
      author: '',
      genre: '',
      currentPage: 0,
      totalPages: 100,
      status: 'ungelesen'
    }
  } else {
    console.error('Fehler beim Speichern:', response.status)
  }
}
</script>

<template>
  <h2><strong>Neues Buch hinzufügen</strong></h2>
  <form @submit.prevent="addBook" class="book-form">
    <input v-model="newBook.title" placeholder="Titel" required />
    <input v-model="newBook.author" placeholder="Autor" required />
    <input v-model="newBook.genre" placeholder="Genre" required />
    <input v-model.number="newBook.currentPage" type="number" min="0" placeholder="Aktuelle Seite" />
    <input v-model.number="newBook.totalPages" type="number" min="1" placeholder="Gesamtseiten" required />
    <select v-model="newBook.status">
      <option value="ungelesen">ungelesen</option>
      <option value="wird gelesen">wird gelesen</option>
      <option value="beendet">beendet</option>
    </select>
    <button type="submit">Speichern</button>
  </form>

  <h2><strong>Meine Bücher</strong></h2>
  <ul class="book-list">
    <li v-for="book in books" :key="book.id" class="book">
      <strong>{{ book.title }}</strong> von {{ book.author }}
      <span class="genre">{{ book.genre }}</span>
      – Seite {{ book.currentPage }} / {{ book.totalPages }}
      <span class="status" :class="book.status.replace(' ', '-')">
        {{ book.status }}
      </span>
    </li>
  </ul>
</template>

<style scoped>
strong { font-weight: bold; }

.book-form {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 24px;
  max-width: 700px;
}

.book-form input,
.book-form select {
  padding: 8px 10px;
  border: 1px solid #ddd;
  border-radius: 6px;
  font-size: 0.95em;
}

.book-form button {
  padding: 8px 16px;
  border: none;
  border-radius: 6px;
  background-color: #4A3B78;
  color: white;
  font-weight: bold;
  cursor: pointer;
}

.book-form button:hover {
  background-color: #382c5c;
}

.book-list { list-style: none; padding: 0; min-width: 700px; }
.book { padding: 8px 12px; margin-bottom: 8px; border: 1px solid #ddd; border-radius: 6px; }

.status { margin-left: 8px; padding: 2px 8px; border-radius: 12px; font-size: 0.85em; }
.ungelesen    { background: #eee;    color: #555; }
.wird-gelesen { background: #fff3cd; color: #856404; }
.beendet      { background: #d4edda; color: #155724; }

.genre {
  margin-left: 8px;
  padding: 2px 8px;
  border-radius: 5px;
  font-size: 0.85em;
  background: #EDE7F6;
  color: #4A3B78;
}
</style>