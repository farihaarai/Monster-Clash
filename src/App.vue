<template>
  <!-- Monster section with health bar -->
  <MDBContainer class="my-4 p-4 border border-white shadow rounded bg-light">
    <h2 class="text-center">Monster</h2>
    <MDBProgress :height="30" class="rounded-pill">
      <MDBProgressBar :value="monsterHealth" :max="100" bg="danger">
        {{ monsterHealth }}%
      </MDBProgressBar>
    </MDBProgress>
    <!-- <p class="text-center fw-bold mt-2">{{ monsterHealth }}%</p> -->
  </MDBContainer>

  <!-- Player section -->
  <MDBContainer class="my-4 p-4 border border-white shadow rounded bg-light ">
    <h2 class="text-center">Player</h2>
    <MDBProgress :height="30" class="rounded-pill">
      <MDBProgressBar :value="playerHealth" :max="100" bg="success">
        {{ playerHealth }}%
      </MDBProgressBar>
    </MDBProgress>
    <!-- <p class="text-center fw-bold mt-2">{{ playerHealth }}%</p> -->
  </MDBContainer>

  <!-- Buttons Section -->
  <MDBContainer class="text-center my-4 p-4 border border-white shadow rounded bg-light">
    <div class="mb-3">
      <MDBBtn color="primary" @click="attackMonster">Attack Monster</MDBBtn>
      <MDBBtn :color="enableSpecialAttack ? 'warning' : 'secondary'" :disabled="!enableSpecialAttack"
        @click="specialAttack">
        Special Attack
      </MDBBtn>
    </div>
    <div>
      <MDBBtn color="info" @click="onHeal">Heal</MDBBtn>
      <MDBBtn color="danger" @click="onSurrender">Surrender</MDBBtn>
    </div>
    <!--  Modal Section -->

    <MDBModal v-model="showModal" centered staticBackdrop :keyboard="false">
      <MDBModalTitle>{{ modalTitle }}</MDBModalTitle>
      <MDBModalBody class="pt-4">
        {{ modalMessage }}
      </MDBModalBody>
      <MDBModalFooter>
        <MDBBtn color="primary" @click="handleModalClose">OK</MDBBtn>
      </MDBModalFooter>
    </MDBModal>

  </MDBContainer>
</template>

<script setup lang="ts">
import { computed, ref, watch } from 'vue';
import {
  MDBContainer,
  MDBProgress,
  MDBProgressBar,
  MDBBtn, MDBModal,
  MDBModalTitle,
  MDBModalBody,
  MDBModalFooter
} from 'mdb-vue-ui-kit';

// Create variables to store health values and attack counts
const playerHealth = ref(100);
const monsterHealth = ref(100);
const attackCount = ref(0);

const showModal = ref(false);
const modalTitle = ref('');
const modalMessage = ref('');


const enableSpecialAttack = computed(() => {
  if (attackCount.value >= 2) {
    return true;
  }
  return false;
})


// Function to get a random number between two values
function getRandom(min: number, max: number) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

// Function to reduce monster health when player attacks
function attackMonster() {
  const playerDamage = getRandom(5, 10);
  console.log("the player attack rate is " + playerDamage);
  monsterHealth.value = Math.max(monsterHealth.value - playerDamage, 0);
  attackPlayer();  // Monster attacks back
  attackCount.value++;
}

// Function for special attack which does more damage
function specialAttack() {
  if (!enableSpecialAttack.value) {
    return;
  }
  const specialDamage = getRandom(10, 15);
  console.log("the player special attack rate is " + specialDamage);
  monsterHealth.value = Math.max(monsterHealth.value - specialDamage, 0);
  attackPlayer();  // Monster attacks back
  attackCount.value = 0;         // Reset attack count after using special
}

// Function to reduce player health when monster attacks
function attackPlayer() {
  if (monsterHealth.value > 0) {
    const monsterDamage = getRandom(8, 12);
    console.log("the monster attack rate is " + monsterDamage);
    playerHealth.value = Math.max(playerHealth.value - monsterDamage, 0);
  }
}

// Function to heal the player
function onHeal() {
  const healDamage = getRandom(8, 15);
  console.log("the player heal rate is " + healDamage);
  playerHealth.value = Math.min(playerHealth.value + healDamage, 100); // Don’t go above 100
  attackPlayer(); // Monster attacks after healing
  attackCount.value = 0; // Reset special attack counter
}

// Function to reset game values (used when surrendering or game ends)
function onSurrender() {
  _reset()
}

function _reset() {
  playerHealth.value = 100;
  monsterHealth.value = 100;
  attackCount.value = 0
}

watch(playerHealth, (newPlayerValue) => {
  if (newPlayerValue <= 0) {
    setTimeout(() => {
      modalTitle.value = 'You Lost!';
      modalMessage.value = 'The monster defeated you!';
      showModal.value = true;
    }, 10);
  }
})

watch(monsterHealth, (newMonsterValue) => {
  if (newMonsterValue <= 0) {
    setTimeout(() => {
      modalTitle.value = 'You Won! 🥇';
      modalMessage.value = 'You defeated the monster!';
      showModal.value = true;
    }, 10);
  }
})

// Optional: After closing the modal, reset the game
function handleModalClose() {
  showModal.value = false;
  _reset();
}

</script>
<style scoped>
#app {
  font-family: Roboto, Helvetica, Arial, sans-serif;
}
</style>
