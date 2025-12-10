<template>
  <div>
    <button @click="onButtonMenu">Open Menu</button>
    <Menu v-if="menuOpen" :selectorPos="selectorPos" :state="menuState" />
  </div>
</template>

<script>
import Menu from '../base_components/Menu.vue';

export default {
  components: {
    Menu
  },
  props: {
    menuOpen: {
      type: Boolean,
      required: true
    },
    pokedexOpen: {
      type: Boolean,
      required: true
    },
    selectorPos: {
      type: Number,
      required: true
    },
    playerX: {
      type: Number,
      required: true
    },
    playerY: {
      type: Number,
      required: true
    },
    facingDirection: {
      type: String,
      required: true
    },
    pokemonRegister: {
      type: Object,
      required: true
    }
  },
  data() {
    return {
      menuState: 'START',
      savingGame: false
    };
  },
  methods: {
    onButtonMenu() {
      this.$emit('toggleMenu');
    },
    async saveGame() {
      this.savingGame = true;
      try {
        const response = await fetch('https://pokemon-backend-62520a453d3a.herokuapp.com/save', {
          method: 'POST',
          headers: {
            'Content-Type': 'application/json'
          },
          body: JSON.stringify({
            x: this.playerX,
            y: this.playerY,
            direction: this.facingDirection,
            pokedex: this.pokemonRegister
          })
        });
        this.menuState = 'SAVED';
        setTimeout(() => {
          this.savingGame = false;
          this.$emit('toggleMenu');
        }, 1000);
      } catch (error) {
        this.savingGame = false;
      }
    },
    handleMenuOption() {
      if (this.selectorPos === 2) {
        this.$emit('toggleMenu');
      } else if (this.selectorPos === 1) {
        this.saveGame();
      } else if (this.selectorPos === 0) {
        this.$emit('openPokedex');
      }
    },
    handleButton(button, isPressed) {
      if (isPressed && this.menuOpen && !this.savingGame && !this.pokedexOpen) {
        if (button === 'A') {
          this.handleMenuOption();
        } else if (button === 'B' || button === 'Menu') {
          this.$emit('toggleMenu');
        }
      }
    },
    handleMovement(direction, isPressed) {
      if (isPressed && this.menuOpen && !this.savingGame && !this.pokedexOpen) {
        let newPos = this.selectorPos;
        if (direction === 'north') {
          newPos = (this.selectorPos === 0) ? this.menuOptions.length - 1 : this.selectorPos - 1;
        } else if (direction === 'south') {
          newPos = (this.selectorPos === this.menuOptions.length - 1) ? 0 : this.selectorPos + 1;
        }
        this.$emit('updateSelectorPos', newPos);
      }
    }
  },
  computed: {
    menuOptions() {
      return this.menuState === 'START' ? [0, 1, 2] : [];
    }
  },
  watch: {
    menuOpen(newVal) {
      if (!newVal) {
        this.$emit('updateSelectorPos', 0);
      }
    }
  }
}
</script>
