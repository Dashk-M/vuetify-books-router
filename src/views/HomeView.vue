<<template>
  <v-container>
    <h1 class="text-h3 mb-6">Моя библиотека</h1>
    <v-row>
      <v-col v-for="book in books" :key="book.id" cols="12" sm="6" md="4">
        <v-card>
          <v-img :src="book.cover" height="200" contain></v-img>
          <v-card-title>{{ book.title }}</v-card-title>
          <v-card-subtitle>{{ book.author }}</v-card-subtitle>
          <v-card-actions>
            <router-link :to="'/book/' + book.id" class="text-primary text-decoration-none">Подробнее</router-link>
            <v-btn icon variant="plain" @click="toggleFavorite(book)">
              <v-icon color="pink">
                {{ book.favorite ? 'mdi-heart' : 'mdi-heart-outline' }}
              </v-icon>
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
import { books } from '../data/books.js'

export default {
  data() {
    return {
      books: books
    }
  },
  methods: {
    toggleFavorite(book) {
      book.favorite = !book.favorite
    }
  }
}
</script>