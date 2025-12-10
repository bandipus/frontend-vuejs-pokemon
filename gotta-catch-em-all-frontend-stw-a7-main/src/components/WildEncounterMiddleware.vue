<template>
    <WildEncounter v-if="wildEncounterStatus" :buttonA="buttonA" :buttonB="buttonB" :state="state"
        :selectorPos="selectorPos" :pokemonId="pokemonId" :isPokemonOwned="isPokemonOwned" />
</template>

<script>
import WildEncounter from '../base_components/WildEncounter.vue';
import { pokemonNames } from '@/globals';

export default {
    name: 'WildEncounterMiddleware',
    props: ['isInWildEncounter', 'pokemonRegister', 'buttonA', 'buttonB', 'movementUp', 'movementDown'],
    components: {
        WildEncounter
    },
    data() {
        return {
            state: 'START',
            selectorPos: 0,
            pokemonId: null,
            isPokemonOwned: false,
        };
    },
    computed: {
        wildEncounterStatus() {
            return this.isInWildEncounter;
        },
    },
    watch: {
        wildEncounterStatus(newValue) {
            if (newValue) {
                this.startWildEncounter();
            } else {
                this.resetWildEncounter();
            }
        },
        buttonA(newVal) {
            if (newVal) {
                this.handleButtonA();
            }
        },
        buttonB(newVal) {
            if (newVal) {
                this.handleButtonB();
            }
        },
        movementUp(newVal) {
            if (newVal && this.isInWildEncounter) {
                this.handleMovementUp();
            }
        },
        movementDown(newVal) {
            if (newVal && this.isInWildEncounter) {
                this.handleMovementDown();
            }
        }
    },
    methods: {
        startWildEncounter() {
            this.calculatePokemonId();
            this.state = 'START';
        },
        resetWildEncounter() {
            this.state = 'START';
            this.selectorPos = 0;
            this.pokemonId = null;
            this.isPokemonOwned = false;
        },
        calculatePokemonId() {
            const randomValue = Math.floor(Math.random() * 10);
            this.pokemonId = randomValue < 5 ? 16 : 19;
            if (this.pokemonRegister[this.pokemonId]) {
                this.isPokemonOwned = true;
            } else {
                this.$emit('updatePokemonSeen');
            }
            
        },
        handleButtonA() {
            if (this.state === 'START') {
                this.state = 'MAIN';
            } else if (this.state === 'MAIN') {
                if (this.selectorPos === 0) {
                    this.capturePokemon();
                } else if (this.selectorPos === 1) {
                    this.state = 'RUNNING_AWAY';
                }
            } else if (this.state === 'RUNNING_AWAY') {
                this.$emit('exitWildEncounter', true);
            } else if (this.state === 'CAUGHT') {
                this.$emit('exitWildEncounter', true);
            }
        },

        handleButtonB() {
            if (this.state === 'START') {
                this.state = 'MAIN';
            } else if (this.state === 'RUNNING_AWAY') {
                this.$emit('exitWildEncounter', true);
            } else if (this.state === 'CAUGHT') {
                this.$emit('exitWildEncounter', true);
            }
        },
        handleMovementUp() {
            if (this.state === 'MAIN') {
                this.selectorPos = (this.selectorPos - 1 + 2) % 2;
            }
        },
        handleMovementDown() {
            if (this.state === 'MAIN') {
                this.selectorPos = (this.selectorPos + 1) % 2;
            }
        },
        capturePokemon() {
            this.state = 'CATCHING';
            const capturedPokemonId = this.pokemonId;
            fetch('https://pokemon-backend-62520a453d3a.herokuapp.com/capture')
                .then(response => {
                    if (response.status === 200) {
                        this.state = 'CAUGHT';
                        this.$emit('updatePokemonOwn');
                        this.$emit('updatePokemonRegister', { id: capturedPokemonId, captured: true });
                    } else {
                        this.state = 'MAIN';
                        this.$emit('updatePokemonRegister', { id: capturedPokemonId, captured: false });
                    }
                })
                .catch(error => {
                });
        }

    },
    mounted() {
        if (this.isInWildEncounter) {
            this.startWildEncounter();
        }
    }
};
</script>
