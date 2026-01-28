<script>
export default {
  props: {
    movie: { type: Object, required: true }
  },
  emits: ['delete-movie', 'toggle-like', 'toggle-favorite'],
  methods: {
    onDelete() {
      this.$emit('delete-movie', this.movie.title)
    },
    onToggleLike() {
      this.$emit('toggle-like', this.movie.title)
    },
    onToggleFavorite() {
      this.$emit('toggle-favorite', this.movie.title)
    }
  }
}
</script>

<template>
  <a :href="movie.link" target="_blank"
    class="list-group-item d-flex justify-content-between align-items-center"
    :class="{ like: movie.liked, fovorite: movie.favorite }"
    @dblclick="onToggleLike"
  >
    <span class="list-group-item-label">{{ movie.title }}</span>

    <input class="list-group-item-input" type="text" :value="movie.viewers" />

    <div class="d-flex align-items-center">
      <button @click="onToggleFavorite" class="btn-cookie" type="button">
        <i class="fa-solid fa-cookie"></i>
      </button>

      <button @click="onDelete" class="btn-trash" type="button">
        <i class="fa-solid fa-trash"></i>
      </button>

      <i class="fa-solid fa-star"></i>
    </div>
  </a>
</template>

<style scoped>

.list-group-item {
    padding: 15px 20px;
    border-bottom: 1px solid #3d5a80;
}

.list-group-item:last-child{
    border-bottom: none;
}

.list-group-item span {
    line-height: 35px;
    font-size: 20px;
    cursor: pointer;
    width: 550px;
}

.list-group-item input {
    line-height: 35px;
    text-align: center;
    font-size: 20px;
    cursor: pointer;
    border: 0;
}

.list-group-item button {
    width: 35px;
    height: 35px;
    margin: 5px;
    font-size: 17px;
    border: none;
    cursor: pointer;
}

.list-group-item .btn-cookie {
    color: #e09f3e;
}

.list-group-item .btn-trash {
    color: #e5383b;
}

.list-group-item .fa-star {
    width: 35px;
    height: 35px;
    text-align: center;
    line-height: 35px;
    font-size: 16px;
    color: #ffd700;
    transition: 0.3 all;
    transform: translateX(30px);
    opacity: 0;
}

.list-group-item.like .fa-star {
    opacity: 1;
    transform: translateX(0);
}

.list-group-item.fovorite .list-group-item-label, 
.list-group-item.fovorite .list-group-item-input{
    color: #e09f3e;
}

.list-group-item.fovorite .btn-star {
    color: #aeaaea;
}
</style>