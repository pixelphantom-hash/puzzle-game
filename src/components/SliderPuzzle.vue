<template>
  <div>
    <h1>Swap the Images to Win</h1>

    <button @click="start" id="start-button">
      Start Game
    </button>

    <button @click="stop" id="stop-button">
      Quit
    </button>

    <p>Elapsed Time: {{ elapsedTime }}</p>

    <h1 v-if="isWinning">
      You Have Won!!
    </h1>

    <div
      class="row"
      :style="{
        gridTemplateColumns: `repeat(${gridSize}, ${pieceWidth}px)`
      }"
    >
      <div
        class="column"
        v-for="(s, index) in shuffledPuzzleArray"
        :key="index"
        @click="swap(index)"
      >
        <img
          :src="require(`../assets/${puzzleId}/${s}`)"
          :style="{
            width: pieceWidth + 'px',
            height: pieceHeight + 'px'
          }"
        />
      </div>
    </div>
  </div>
</template>

<script>
import moment from "moment";

export default {
  name: "SliderPuzzle",

  props: {
    puzzleId: {
      type: String,
      default: "cut-easy",
    },

    gridSize: {
      type: Number,
      default: 3,
    },
  },

  data() {
    return {
      correctPuzzleArray: [],
      shuffledPuzzleArray: [],
      indexesToSwap: [],
      timer: null,
      startDateTime: new Date(),
      currentDateTime: new Date(),
    };
  },

  computed: {
    pieceWidth() {
      return 500 / this.gridSize;
    },

    pieceHeight() {
      return 375 / this.gridSize;
    },

    isWinning() {
      for (let i = 0; i < this.correctPuzzleArray.length; i++) {
        if (this.correctPuzzleArray[i] !== this.shuffledPuzzleArray[i]) {
          return false;
        }
      }
      return true;
    },

    elapsedDiff() {
      const currentDateTime = moment(this.currentDateTime);
      const startDateTime = moment(this.startDateTime);
      return currentDateTime.diff(startDateTime);
    },

    elapsedTime() {
      return moment.utc(this.elapsedDiff).format("HH:mm:ss");
    },
  },

  watch: {
    puzzleId: {
      immediate: true,
      handler() {
        this.generatePuzzle();
      },
    },
  },

  methods: {
    generatePuzzle() {
      const totalPieces = this.gridSize * this.gridSize;

      this.correctPuzzleArray = [];

      for (let i = 1; i <= totalPieces; i++) {
        this.correctPuzzleArray.push(
          `image_part_${String(i).padStart(3, "0")}.jpg`
        );
      }

      this.shuffledPuzzleArray = [...this.correctPuzzleArray].sort(
        () => Math.random() - 0.5
      );
    },

    swap(index) {
      if (!this.timer) return;

      if (this.indexesToSwap.length < 2) {
        this.indexesToSwap.push(index);
      }

      if (this.indexesToSwap.length === 2) {
        const [index1, index2] = this.indexesToSwap;

        [
          this.shuffledPuzzleArray[index1],
          this.shuffledPuzzleArray[index2],
        ] = [
          this.shuffledPuzzleArray[index2],
          this.shuffledPuzzleArray[index1],
        ];

        this.indexesToSwap = [];
      }
    },

    start() {
      this.resetTime();

      this.generatePuzzle();

      this.indexesToSwap = [];

      this.timer = setInterval(() => {
        this.currentDateTime = new Date();

        if (this.isWinning) {
          clearInterval(this.timer);
          this.timer = null;
        }
      }, 1000);
    },

    stop() {
      clearInterval(this.timer);
      this.timer = null;
    },

    resetTime() {
      this.startDateTime = new Date();
      this.currentDateTime = new Date();
    },
  },
};
</script>

<style scoped>
.row {
  display: inline-grid;
  justify-content: center;
  gap: 0;
  margin-top: 20px;
}

.column {
  cursor: pointer;
}

.column img {
  display: block;
  border-radius: 0;
  border: none;
}

#start-button,
#stop-button {
  margin: 10px;
}
</style>
