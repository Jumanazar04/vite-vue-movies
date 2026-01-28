<template>
    <div class="component">
    <h1>
        Kino qo'shish
    </h1>
    <form class="form d-flex justify-content-between  flex-column">
        <div class="mb-3"><input
            type="text"
            class="form-control p-3"
            v-model="movieName"
            @input="(e) => console.log(e.target.value)"
            placeholder="Film nomi"
            />
        </div>
        <div class="mb-3">
            <input type="number" class="form-control p-3" v-model="viewersCount" placeholder="Korishlar soni" />
        </div>
        <div class="mb-3">
            <input type="text" class="form-control p-3" v-model="link" placeholder="Kino linki" />
        </div>
        <button @click="addMovie" type="submit" class="btn btn-primary">Kino qo'shish</button>
    </form>
    </div>
</template>

<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add-movie'])

const movieName = ref('')
const viewersCount = ref('')
const link = ref('')

const addMovie = (e) => {
  e.preventDefault()

  const newMovie = {
    title: movieName.value.trim(),
    viewers: Number(viewersCount.value),
    liked: false,
    favorite: false,
    link: link.value.trim()
  }

  if (!newMovie.title) return

  emit('add-movie', newMovie)

  movieName.value = ''
  viewersCount.value = ''
}
</script>


<style scoped>
.component {
  border: 1px solid #ccc;
  padding: 20px;
  margin-bottom: 10px;
  box-shadow: 2px 2px 5px rgba(0, 0, 0, 0.1);
}

</style>