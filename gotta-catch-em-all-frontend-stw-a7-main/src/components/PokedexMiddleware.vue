<template>
  <div>
    <Pokedex v-if="pokedexOpen" :numberOfOwnedPokemons="numberOfOwnedPokemons"
      :numberOfSeenPokemons="numberOfSeenPokemons" :pokemonsInfo="pokemonsInfo" />
  </div>
</template>

<script>
import Pokedex from '../base_components/Pokedex.vue';
import { pokemonNames } from '@/globals';

export default {
  components: {
    Pokedex
  },
  props: {
    pokedexOpen: Boolean,
    pokemonRegister: Object,
    numberOfOwnedPokemons: Number,
    numberOfSeenPokemons: Number,
  },
  computed: {
    pokemonsInfo() {
      return this.pokemonsInfo = [{ 'id': '19', 'owned': true, 'name': pokemonNames[19]['name'] }]

      // this.pokemonsInfo = [];

      // for (let id in this.pokemonRegister) {
      //     this.pokemonsInfo.push({"id": id, "owned": this.pokemonRegister[id], "name": pokemonNames[id]['name']});
      // }

      // return this.pokemonsInfo;
    }
  }
}
</script>
