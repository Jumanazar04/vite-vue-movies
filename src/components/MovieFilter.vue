<template>
  <div class="movie-filter">
    <h3 class="mb-2">Film qidirish</h3>

    <input
      class="form-control search-input"
      type="text"
      placeholder="Kinolarni qidirish..."
      :value="search"
      @input="onSearch"
    />

    <div class="mt-2 d-flex gap-2">
      <button
        type="button"
        class="btn"
        :class="filter === 'all' ? 'btn-dark' : 'btn-outline-dark'"
        @click="setFilter('all')"
      >
        Barcha kinolar
      </button>

      <button
        type="button"
        class="btn"
        :class="filter === 'popular' ? 'btn-dark' : 'btn-outline-dark'"
        @click="setFilter('popular')"
      >
        Eng ko'p ko'rilgan
      </button>

      <button
        type="button"
        class="btn"
        :class="filter === 'favorite' ? 'btn-dark' : 'btn-outline-dark'"
        @click="setFilter('favorite')"
      >
        Mashxur kino'lar
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    search: { type: String, default: '' },
    filter: { type: String, default: 'all' }
  },
  emits: ['search', 'filter-change'],
  methods: {
    onSearch(e) {
      this.$emit('search', e.target.value)
    },
    setFilter(name) {
      this.$emit('filter-change', name)
    }
  }
}
</script>

<style scoped>
.search-input {
  margin: 10px 0;
  padding: 14px;
  border-radius: 4px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}
</style>
