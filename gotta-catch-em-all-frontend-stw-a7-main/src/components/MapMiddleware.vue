<template>
  <div>
    <Map :playerX="computedPlayerX" :playerY="computedPlayerY" @onStartedMoving="handleStartedMoving"
      @onFinishedMoving="handleFinishedMoving" @onEnteredGrass="handleEnteredGrass"
      @onExitedGrass="handleExitedGrass" />
  </div>
</template>

<script>
import Map from '@/base_components/Map.vue';
import { blocks, isBlockWalkable } from '@/globals';

export default {
  name: 'MapMiddleware',
  components: {
    Map
  },
  props: {
    playerX: {
      type: Number,
      required: true
    },
    playerY: {
      type: Number,
      required: true
    },
    isMoving: {
      type: Boolean,
      required: true
    },
    isInWildEncounter: {
      type: Boolean,
      required: true
    },
    menuOpen: {
      type: Boolean,
      required: true
    },
    pokedexOpen: {
      type: Boolean,
      required: true
    }
  },
  data() {
    return {
      computedPlayerX: this.playerX,
      computedPlayerY: this.playerY
    };
  },
  methods: {
    handleStartedMoving() {
      this.$emit('onStartedMoving');
    },
    handleFinishedMoving() {
      this.$emit('onFinishedMoving');
    },
    async handleEnteredGrass() {
      try {
        const response = await fetch('https://pokemon-backend-62520a453d3a.herokuapp.com/enter_grass');
        if (response.status === 400) {
          this.$emit('wildEncounter', true);
        }
      } catch (error) {
        console.error('Error entering grass:', error);
      }
    },
    async handleExitedGrass() {
      try {
        await fetch('https://pokemon-backend-62520a453d3a.herokuapp.com/leave_grass');
        this.$emit('wildEncounter', false);
      } catch (error) {
        console.error('Error leaving grass:', error);
      }
    },
    updatePosition() {
      if (this.isMoving || this.isInWildEncounter || this.menuOpen || this.pokedexOpen) {
        return;
      }
      let newX = this.computedPlayerX;
      let newY = this.computedPlayerY;
      switch (this.$root.currentDirection) {
        case 'north':
          newY -= 1;
          break;
        case 'south':
          newY += 1;
          break;
        case 'east':
          newX -= 1;
          break;
        case 'west':
          newX += 1;
          break;
      }

      if (newX >= 0 && newX < blocks[0].length && newY >= 0 && newY < blocks.length) {
        const blockType = blocks[newY][newX];
        if (isBlockWalkable[blockType]) {
          this.computedPlayerX = newX;
          this.computedPlayerY = newY;
        }
      }
    }
  },
  watch: {
    playerX(newX) {
      this.computedPlayerX = newX;
    },
    playerY(newY) {
      this.computedPlayerY = newY;
    },
    isMoving(newVal) {
      if (newVal) {
        this.updatePosition();
      }
    }
  },
  mounted() {
    this.computedPlayerX = this.playerX;
    this.computedPlayerY = this.playerY;
  }
}
</script>
