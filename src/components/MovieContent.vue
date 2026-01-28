<template>
    <div class="movie-content">
        <h2>Filmlar soni: {{ allMovies }}</h2>
        <h3>Sevimli film: {{ favoriteMovies }}</h3>
    </div>
</template>

<script>
    export default {
        props: {
            allMovies: {
                type: Number,
                required: true
            },
            favoriteMovies: {
                type: Number,
                required: true
            }
        },

    };

</script>

<style scoped>

</style>