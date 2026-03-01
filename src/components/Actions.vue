<template>
  <button class="button" @click="iniciar" :disabled="running">
    <span class="icon">
      <i class="fas fa-play"></i>
    </span>
    <span>play</span>
  </button>

  <button class="button" @click="finalizar" :disabled="!running">
    <span class="icon">
      <i class="fas fa-stop"></i>
    </span>
    <span>stop</span>
  </button>
</template>

<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "Actions-btn",
  props: {
    running: {
      type: Boolean,
      default: false,
    },
  },
  emits: ["aoClicarIniciar", "aoClicarFinalizar"],
  methods: {
    iniciar() {
      this.$emit("aoClicarIniciar");
    },
    finalizar() {
      this.$emit("aoClicarFinalizar");
    },
  },
});
</script>

<style>
.button {
  background: #fff;
  color: #000;
}

.button:disabled {
  background: #fff;
}
</style>
