<template>
  <div id="app">
    <h1>Custom Puzzle Game</h1>

    <PuzzlePage @puzzle-changed="changePuzzle" />

    <RecordsPage />

    <SliderPuzzle
      :puzzleId="selectedPuzzle.id"
      :gridSize="selectedPuzzle.size"
    />
  </div>
</template>

<script>
import SliderPuzzle from "./components/SliderPuzzle.vue";
import PuzzlePage from "./components/Puzzles.vue";
import RecordsPage from "./components/Records.vue";

export default {
  name: "App",

  components: {
    SliderPuzzle,
    PuzzlePage,
    RecordsPage,
  },

  data() {
    return {
      selectedPuzzle: {
        id: "cut-easy",
        size: 3,
      },
    };
  },

  methods: {
    changePuzzle(puzzle) {
      this.selectedPuzzle = puzzle;
    },
  },
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  text-align: center;
  color: #2c3e50;
  margin-top: 40px;
}

button {
  padding: 10px 12px;
  width: 125px;
  background: rgba(17, 46, 17, 0.84);
  color: white;
  font-weight: bold;
  cursor: pointer;
  border: none;
  border-radius: 8px;
}
</style>
