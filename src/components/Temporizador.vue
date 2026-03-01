<template>
  <div class="is-flex is-align-items-center is-justify-content-space-between">
    <Cronometro :tempo-em-segundos="tempoEmSegundos" />
    <Actions
      :running="running"
      @ao-clicar-iniciar="iniciar"
      @ao-clicar-finalizar="finalizar"
    />
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";
import Cronometro from "./Cronometro.vue";
import Actions from "./Actions.vue";

export default defineComponent({
  name: "Temporizador-Form",
  components: {
    Cronometro,
    Actions,
  },
  data() {
    return {
      tempoEmSegundos: 0,
      cronometro: 0,
      running: false,
    };
  },
  emits: ["aoTemporizadorFinalizado"],
  methods: {
    iniciar() {
      if (this.running) return;

      this.running = true;

      this.cronometro = setInterval(() => {
        this.tempoEmSegundos += 1;
      }, 1000);
    },
    finalizar() {
      this.running = false;
      clearInterval(this.cronometro);
      this.$emit("aoTemporizadorFinalizado", this.tempoEmSegundos);
      this.tempoEmSegundos = 0;
    },
  },
});
</script>
