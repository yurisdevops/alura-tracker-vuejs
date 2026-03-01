<template>
  <header>
    <h1><img src="../assets/logo.png" alt="" /></h1>
    <button class="button" @click="alterarTema">{{ textoBotao }}</button>
  </header>
</template>

<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "BarraLateral",
  emits: ["aoClicarAlterarTema"],
  data() {
    return {
      modoEscuro: false,
    };
  },
  computed: {
    textoBotao() {
      if (this.modoEscuro) {
        return "Alterar Tema - Modo Escuro";
      }
      return "Alterar Tema - Modo Claro";
    },
  },
  methods: {
    alterarTema() {
      this.modoEscuro = !this.modoEscuro;
      this.$emit("aoClicarAlterarTema", this.modoEscuro);
    },
  },
});
</script>

<style scoped>
header {
  background: #0d3b66;
  width: 100%;
  height: 100vh;
  padding: 1rem;
  text-align: center;
}

@media only screen and (max-width: 768px) {
  header {
    padding: 2.5rem;
    height: auto;
  }
}
</style>
