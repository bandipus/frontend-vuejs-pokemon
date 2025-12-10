<template>
    <div>
        <Player :facing="facingDirection" :movementType="movementType" />
    </div>
</template>

<script>
import Player from '../base_components/Player.vue';

export default {
    name: 'PlayerMiddleware',
    components: {
        Player
    },
    props: {
        initialFacingDirection: {
            type: String,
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
        },
        isPressed: {
            type: Boolean,
            required: false,
            default: false
        }
    },
    data() {
        return {
            facingDirection: this.initialFacingDirection,
            movementType: 'standing'
        };
    },
    watch: {
        initialFacingDirection(newDirection) {
            this.handleDirectionChange(newDirection);
        },
        isPressed(newIsPressed) {
            this.handlePressedChange(newIsPressed);
        },
        isMoving(newIsMoving) {
            this.handleMovingChange(newIsMoving);
        },
        isInWildEncounter(newIsInWildEncounter) {
            this.handleWildEncounterChange(newIsInWildEncounter);
        },
        menuOpen(newMenuOpen) {
            this.handleMenuOpenChange(newMenuOpen);
        },
        pokedexOpen(newPokedexOpen) {
            this.handlePokedexOpenChange(newPokedexOpen);
        }
    },
    methods: {
        handleDirectionChange(newDirection) {
            if (!this.isInWildEncounter && !this.menuOpen && !this.pokedexOpen && this.isPressed) {
                this.facingDirection = newDirection;
                this.$emit('updateFacingDirection', newDirection)
            }
        },
        handlePressedChange(newIsPressed) {
            if (!this.isInWildEncounter && !this.menuOpen && !this.pokedexOpen) {
                this.updateMovementType(newIsPressed);
                this.movementType = 'walking';
            }
        },
        handleMovingChange(newIsMoving) {
            if (newIsMoving) {
                this.movementType = 'walking';
            } else {
                this.updateMovementType(this.isPressed);
            }
        },
        handleWildEncounterChange(newIsInWildEncounter) {
            if (newIsInWildEncounter) {
                this.movementType = 'standing';
            } else {
                this.updateMovementType(this.isPressed);
            }
        },
        handleMenuOpenChange(newMenuOpen) {
            if (newMenuOpen) {
                this.movementType = 'standing';
            } else {
                this.updateMovementType(this.isPressed);
            }
        },
        handlePokedexOpenChange(newPokedexOpen) {
            if (newPokedexOpen) {
                this.movementType = 'standing';
            } else {
                this.updateMovementType(this.isPressed);
            }
        },
        updateMovementType(isPressed) {
            if (this.isInWildEncounter || this.menuOpen || this.pokedexOpen) {
                this.movementType = 'standing';
            } else if (isPressed) {
                this.movementType = 'walking';
            } else {
                this.movementType = 'standing';
            }
        }
    }
};
</script>
