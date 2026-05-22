<template>
  <div class="options-container">
    <h3>Select a Puzzle Challenge</h3>

    <div class="card">
      <div v-for="p of puzzles" :key="p.id" class="row">
        <div>
          <img :src="require(`../assets/${p.image}`)" />
        </div>

        <div>
          <h2>{{ p.title }}</h2>
          <p>{{ p.grid }} Grid</p>
        </div>

        <div class="play-button">
          <button @click="selectPuzzle(p)">Play</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "Puzzle-component",

  data() {
    return {
      puzzles: [
        {
          id: "cut-easy",
          image: "easy.jpg",
          title: "Easy",
          grid: "3 x 3",
          size: 3,
        },
        {
          id: "cut-medium",
          image: "medium.jpg",
          title: "Medium",
          grid: "4 x 4",
          size: 4,
        },
        {
          id: "cut-hard",
          image: "hard.jpg",
          title: "Hard",
          grid: "5 x 5",
          size: 5,
        },
      ],
    };
  },

  methods: {
    selectPuzzle(puzzle) {
      this.$emit("puzzle-changed", puzzle);
    },
  },
};
</script>

<style scoped>
.row {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background: rgba(255, 0, 0, 0.093);
  margin: auto;
  padding: 20px;
  border-radius: 12px;
}

.card {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 20px;
}

.row img {
  width: 300px;
  height: 220px;
  object-fit: cover;
  border-radius: 10px;
}
</style>
