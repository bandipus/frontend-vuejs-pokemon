<template>
  <div id="app" v-if="infoCargada">
    <ControlsFrame @onMovementUp="handleMovement('north', $event)" @onMovementDown="handleMovement('south', $event)"
      @onMovementLeft="handleMovement('west', $event)" @onMovementRight="handleMovement('east', $event)"
      @onButtonA="handleButton('A', $event)" @onButtonB="handleButton('B', $event)"
      @onButtonMenu="handleButton('Menu', $event)" />
    <MapMiddleware :playerX="playerX" :playerY="playerY" :isMoving="isMoving" :isInWildEncounter="isInWildEncounter"
      :menuOpen="menuOpen" :pokedexOpen="pokedexOpen" @onStartedMoving="handleStartedMoving"
      @onFinishedMoving="handleFinishedMoving" @onEnteredGrass="handleEnteredGrass" @onExitedGrass="handleExitedGrass"
      @wildEncounter="handleWildEncounter" />
    <PlayerMiddleware :initialFacingDirection="facingDirection" :isMoving="isMoving"
      :isInWildEncounter="isInWildEncounter" :menuOpen="menuOpen" :pokedexOpen="pokedexOpen" :isPressed="isPressed"
      @updateFacingDirection="updateFacingDirection" />
    <WildEncounterMiddleware :isInWildEncounter="isInWildEncounter" :pokemonRegister="pokemonRegister"
      :buttonA="buttonA" :buttonB="buttonB" :movementUp="movementUp" :movementDown="movementDown"
      @exitWildEncounter="handleExitWildEncounter" @updatePokemonRegister="handleUpdatePokemonRegister"
      @updatePokemonSeen="handleUpdatePokemonSeen" @updatePokemonOwn="handleUpdatePokemonOwn" />
    <MenuMiddleware ref="menuMiddleware" :pokemonRegister="pokemonRegister" :menuOpen="menuOpen"
      :pokedexOpen="pokedexOpen" :selectorPos="selectorPos" :playerX="playerX" :playerY="playerY"
      :facingDirection="facingDirection" @toggleMenu="toggleMenu" @updateSelectorPos="updateSelectorPos"
      @openPokedex="openPokedex" />
    <PokedexMiddleware :numberOfOwnedPokemons="numberOfOwnedPokemons" :numberOfSeenPokemons="numberOfSeenPokemons"
      :pokemonsInfo="pokemonsInfo" :pokedexOpen="pokedexOpen" :pokemonRegister="pokemonRegister"
      @closePokedex="closePokedex" />
  </div>
</template>

<script>
import ControlsFrame from './base_components/ControlsFrame.vue';
import MapMiddleware from './components/MapMiddleware.vue';
import PlayerMiddleware from './components/PlayerMiddleware.vue';
import WildEncounterMiddleware from './components/WildEncounterMiddleware.vue';
import MenuMiddleware from './components/MenuMiddleware.vue';
import PokedexMiddleware from './components/PokedexMiddleware.vue';
import { blocks, isBlockWalkable, pokemonNames } from '@/globals';

export default {
  name: 'App',
  components: {
    ControlsFrame,
    MapMiddleware,
    PlayerMiddleware,
    WildEncounterMiddleware,
    MenuMiddleware,
    PokedexMiddleware
  },
  data() {
    return {
      playerX: 0,
      playerY: 0,
      facingDirection: 'south',
      isMoving: false,
      isInWildEncounter: false,
      menuOpen: false,
      pokedexOpen: false,
      pokemonRegister: [],
      numberOfOwnedPokemons: 0,
      numberOfSeenPokemons: 0,
      pokemonsInfo: [],
      isPressed: false,
      moveRequest: null,
      selectorPos: 0,
      buttonA: false,
      buttonB: false,
      movementUp: false,
      movementDown: false,
      infoCargada: false,
    }
  },
  methods: {
    handleMovement(direction, isPressed) {
      if (this.menuOpen || this.pokedexOpen || this.isInWildEncounter) {
        if (this.menuOpen) {
          this.$refs.menuMiddleware.handleMovement(direction, isPressed);
        } else if (this.isInWildEncounter) {
          if (direction === 'north') {
            this.movementUp = isPressed;
          } else if (direction === 'south') {
            this.movementDown = isPressed;
          }
        }
        return;
      }

      this.facingDirection = direction;
      this.isPressed = isPressed;
      if (isPressed) {
        this.movePlayerContinuously(direction);
      } else {
        cancelAnimationFrame(this.moveRequest);
        this.moveRequest = null;
      }
    },
    handleButton(button, isPressed) {
      if (this.menuOpen) {
        this.$refs.menuMiddleware.handleButton(button, isPressed);
      } else if (this.isInWildEncounter) {
        if (button === 'A') {
          this.buttonA = isPressed;
        } else if (button === 'B') {
          this.buttonB = isPressed;
        }
      } else if (button === 'Menu' && isPressed) {
        this.toggleMenu();
      } else if (button === 'B' && isPressed && this.pokedexOpen) {
        this.closePokedex();
      }
    },
    handleUpdatePokemonRegister(data) {
      this.pokemonRegister = [];
      this.pokemonRegister.push(data);
    },
    handleUpdatePokemonSeen() {
      this.numberOfSeenPokemons = this.numberOfSeenPokemons + 1;
    },
    handleUpdatePokemonOwn() {
      this.numberOfOwnedPokemons = this.numberOfOwnedPokemons + 1;
    },
    toggleMenu() {
      this.menuOpen = !this.menuOpen;
      if (this.menuOpen) {
        this.pokedexOpen = false;
      }
    },
    openPokedex() {
      this.pokedexOpen = true;
      this.menuOpen = false;
    },
    closePokedex() {
      this.pokedexOpen = false;
      this.menuOpen = true;
    },
    handleExitWildEncounter() {
      this.isMoving = false;
      this.isInWildEncounter = false;
    },
    updateSelectorPos(newPos) {
      this.selectorPos = newPos;
    },
    updateFacingDirection(newDirection) {
      this.facingDirection = newDirection
    },
    movePlayerContinuously(direction) {
      const move = () => {
        this.updatePlayerPosition(direction);
        if (this.isPressed) {
          this.moveRequest = requestAnimationFrame(move);
        }
      };
      move();
    },
    updatePlayerPosition(direction) {
      if (this.isMoving || this.isInWildEncounter || this.menuOpen || this.pokedexOpen) {
        return;
      }

      let newX = this.playerX;
      let newY = this.playerY;
      switch (direction) {
        case 'north':
          newY -= 1;
          break;
        case 'south':
          newY += 1;
          break;
        case 'west':
          newX -= 1;
          break;
        case 'east':
          newX += 1;
          break;
      }

      if (newY >= 0 && newY < blocks.length && newX >= 0 && newX < blocks[0].length) {
        const blockType = blocks[newY][newX];
        if (isBlockWalkable[blockType]) {
          this.playerX = newX;
          this.playerY = newY;
          this.facingDirection = direction;
        }
      }
    },
    handleStartedMoving() {
      this.isMoving = true;
    },
    handleFinishedMoving() {
      this.isMoving = false;
    },
    handleEnteredGrass() {
      this.isInWildEncounter = true;
    },
    handleExitedGrass() {
      this.isInWildEncounter = false;
    },
    handleWildEncounter(status) {
      this.isInWildEncounter = status;
    },
    async fetchInitialInfo() {
      try {
        const response = await fetch('https://pokemon-backend-62520a453d3a.herokuapp.com/initial_info');
        const data = await response.json();
        this.playerX = data.x;
        this.playerY = data.y;
        this.facingDirection = data.direction;
        this.pokemonRegister = data.pokedex;
      } catch (error) {
        console.error('Error fetching initial info:', error);
      } finally {
        this.infoCargada = true;
      }
    }
  },
  mounted() {
    this.fetchInitialInfo();
  }
}
</script>
