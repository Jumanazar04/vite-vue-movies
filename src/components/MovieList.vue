<template>
  <ul class="list-group movie-list">
    <MovieListItem
      v-for="movie in movies"
      :key="movie.title"
      :movie="movie"
      @delete-movie="$emit('delete-movie', $event)"
      @toggle-like="$emit('toggle-like', $event)"
      @toggle-favorite="$emit('toggle-favorite', $event)"
    />
  </ul>
</template>

<script>
import MovieListItem from './MovieListItem.vue'

export default {
  components: { MovieListItem },
  props: {
    movies: { type: Array, required: true }
  },
  emits: ['delete-movie', 'toggle-like', 'toggle-favorite']
}
</script>




<style scoped>
.component {
  border: 1px solid #ccc !important;
  padding: 20px !important;
  margin-bottom: 10px;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.1);
}
</style>