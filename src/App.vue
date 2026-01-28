<script setup>
import { computed, ref } from 'vue'

import MovieContent from './components/MovieContent.vue'
import MovieFilter from './components/MovieFilter.vue'
import MovieList from './components/MovieList.vue'
import MovieAdd from './components/MovieAdd.vue'

const movies = ref([
  { title: 'Inception', viewers: 1500, liked: true, favorite: true, link: 'http://asilmedia.org/10761-muqaddima-uzbek-tilida-2010-ozbek-tarjima-kino-hd.html' },
  { title: 'The Dark Knight', viewers: 2000, liked: false, favorite: false, link: 'http://asilmedia.org/8580-betmen-jokerga-qarshi-qora-ritsar-temnyy-rycar-betmen-protiv-dzhokera-hd-uzbek-ozbek-tilida-tas-ix-skachat-download.html' },
  { title: 'Interstellar', viewers: 1800, liked: false, favorite: false, link: 'https://kinobor.info/tarjima-kinolar/2907-interstellar-uzbek-tilida.html' },
  { title: 'Parasite', viewers: 2200, liked: false, favorite: false, link: 'http://asilmedia.org/10518-parazit-uzbek-tilida-ozbekcha-tarjima-kino-2019-hd.html' },
  { title: 'Avengers: Endgame', viewers: 2500, liked: false, favorite: false, link: 'https://m.ok.ru/video/1278204316359' },
  { title: 'Jumanji', viewers: 1300, liked: false, favorite: false, link: 'http://asilmedia.org/10725-jumanji-1-uzbek-tilida-1995-kino-hd.html' },
  { title: 'Titanic', viewers: 3000, liked: false, favorite: false, link: 'https://tarjima-kinolar.net/load/triller/titanik_uzbek_tilida_1997_kino_skachat_fhd/27-1-0-3894' },
  { title: 'The Matrix', viewers: 1700, liked: false, favorite: false, link: 'http://asilmedia.org/9269-matritsa-matrix-matriks-uzbek-tilida-1999-hd-ozbek-tarjima-tas-ix-skachat.html' },
  { title: 'Forrest Gump', viewers: 1600, liked: false, favorite: false, link: 'https://kinolar.tv/load/komedija/forrest_gamp_uzbek_tilida_1994_kino_skachat_fhd/17-1-0-5107' },
  { title: 'The Godfather', viewers: 2400, liked: false, favorite: false, link: 'http://asilmedia.org/9057-choqintirgan-ota-1-uzbek-tarjima-1972-hd-ozbek-tilida-tas-ix-skachat.html'  }
])
const searchTerm = ref('')
const activeFilter = ref('all')

const addMovie = (newMovie) => {
  movies.value.push(newMovie);
};


const filteredMovies = computed(() => {
  const q = searchTerm.value.trim().toLowerCase()
  let list = movies.value.filter(m => m.title.toLowerCase().includes(q))

  if (activeFilter.value === 'popular') {
    list = list.filter(m => Number(m.viewers) >= 2000)
  }
  if (activeFilter.value === 'favorite') {
    list = list.filter(m => m.favorite === true)
  }
  return list
})

function onSearch (val) {
      searchTerm.value = val
}
function onFilterChange(name) {
      activeFilter.value = name
}


const deleteMovie = (title) => {
  movies.value = movies.value.filter(m => m.title !== title)
}

const toggleLike = (title) => {
  const m = movies.value.find(x => x.title === title)
  if (m) m.liked = !m.liked
}

const toggleFavorite = (title) => {
  const m = movies.value.find(x => x.title === title)
  if (m) m.favorite = !m.favorite
}

const favoriteMovies = () => {
  return movies.value.filter(m => m.favorite)
}

</script>

<template>
  <div class="app container p-4">
    <MovieContent :allMovies="movies.length" :favoriteMovies="favoriteMovies().length" class="component" />
    <MovieFilter class="component" 
        :popularMovies="popularMovies" 
        :favoriteMovies="favoriteMovies"
        :search="searchTerm"
        :filter="activeFilter"
        @search="onSearch"
        @filter-change="onFilterChange" />
    <MovieList :movies="filteredMovies" class="component"   
        @delete-movie="deleteMovie"
        @toggle-like="toggleLike"
        @toggle-favorite="toggleFavorite"/>
    <MovieAdd class="component" @add-movie="addMovie" />
  </div>

</template>

<style>
.component {
  border: 1px solid #ccc;
  padding: 20px;
  margin-bottom: 10px;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.1);
}
</style>
