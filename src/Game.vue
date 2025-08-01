<template>
    <MDBContainer class="my-4 p-4 border border-white shadow rounded bg-light">
        <h2>Monster</h2>
        <MDBProgress :height="30">
            <MDBProgressBar :value="monsterHealth" :max="100" bg="danger">
                {{ monsterHealth }}%
            </MDBProgressBar>
        </MDBProgress>
    </MDBContainer>

    <MDBContainer class="my-4 p-4 border border-white shadow rounded bg-light">
        <h2>Player</h2>
        <MDBProgress :height="30">
            <MDBProgressBar :value="playerHealth" :max="100" bg="success">
                {{ playerHealth }}%
            </MDBProgressBar>
        </MDBProgress>
    </MDBContainer>

    <MDBContainer>
        <MDBBtn @click="attackMonster" color="primary">Attack Monster</MDBBtn>
        <MDBBtn @click="specialAttack" :color="enableSpecialAttack ? 'warning' : 'secondary'"
            :disabled="!enableSpecialAttack">Special Attack</MDBBtn>
        <MDBBtn @click="onHeal" color="info">Heal</MDBBtn>
        <MDBBtn @click="onSurrender" color="danger">Surrender</MDBBtn>
    </MDBContainer>

    <MDBModal v-model="showModal" centered staticBackdrop :keyboard="false">
        <MDBModalTitle>{{ modalTitle }}</MDBModalTitle>
        <MDBModalBody>{{ modalMessage }}</MDBModalBody>
        <MDBModalFooter>
            <MDBBtn color="primary" @click="handleModalClose">OK</MDBBtn>
        </MDBModalFooter>
    </MDBModal>
</template>

<script setup lang="ts">
import { MDBBtn, MDBContainer, MDBModal, MDBModalBody, MDBModalFooter, MDBModalTitle, MDBProgress, MDBProgressBar } from 'mdb-vue-ui-kit';
import { computed, ref, watch } from 'vue';

const monsterHealth = ref(100)
const playerHealth = ref(100)
const attackCount = ref(0)

const showModal = ref(false)
const modalTitle = ref('')
const modalMessage = ref('')

const enableSpecialAttack = computed(() => {
    if (attackCount.value >= 2) {
        return true
    }
    return false
})

// Function to get a random number between two values
function getRandom(min: number, max: number) {
    return Math.floor(Math.random() * (max - min + 1)) + min;
}

function attackMonster() {
    const playerDamage = getRandom(5, 10)
    monsterHealth.value = Math.max(monsterHealth.value - playerDamage, 0)
    attackPlayer()
    attackCount.value++
}

function attackPlayer() {
    if (monsterHealth.value > 0) {
        const monsterDamage = getRandom(8, 12)
        playerHealth.value = Math.max(playerHealth.value - monsterDamage, 0)
    }
}

function specialAttack() {
    if (!enableSpecialAttack) {
        return
    }
    const specialDamage = getRandom(10, 15)
    monsterHealth.value = Math.max(monsterHealth.value - specialDamage, 0)
    attackPlayer();
    attackCount.value = 0
}

function onHeal() {
    const healDamage = getRandom(8, 15)
    playerHealth.value = Math.min(playerHealth.value + healDamage, 100)
    attackPlayer()
    attackCount.value = 0
}

function onSurrender() {
    reset()
}

function reset() {
    monsterHealth.value = 100;
    playerHealth.value = 100;
    attackCount.value = 0
}

function handleModalClose() {
    showModal.value = false
    reset()
}

watch(playerHealth, (newPlayerValue) => {
    if (playerHealth.value <= 0) {
        showModal.value = true
        modalTitle.value = 'You Lost!';
        modalMessage.value = 'The monster defeated you!';
    }
})

watch(monsterHealth, (newMonsterValue) => {
    if (monsterHealth.value <= 0) {
        modalTitle.value = 'You Won!';
        modalMessage.value = 'You defeated the monster!';
        showModal.value = true;
    }
})

</script>

<style scoped>
#app {
    font-family: Roboto, Helvetica, Arial, sans-serif;
}
</style>