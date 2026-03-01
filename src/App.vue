<template>
  <main
    class="columns is-gapless is-multiline"
    :class="{ 'dark-theme': modoEscuro }"
  >
    <div class="column is-one-quarter">
      <BarraLateral @ao-clicar-alterar-tema="trocarTema" />
    </div>
    <div class="column is-three-quarter content">
      <Formulario @ao-salvar-tarefa="salvarTarefa" />
      <div class="lista">
        <Tarefa v-for="(t, index) in tarefas" :key="index" :tarefa="t" />
      </div>
      <Box v-if="listaVazia">Você não está muito produtivo hoje</Box>
    </div>
  </main>
</template>

<script lang="ts">
import { defineComponent } from "vue";
import BarraLateral from "./components/BarraLateral.vue";
import Formulario from "./components/Formulario.vue";
import Tarefa from "./components/Tarefa.vue";
import type ITarefa from "./interfaces/ITarefa";
import Box from "./components/Box.vue";

export default defineComponent({
  name: "App",
  components: {
    BarraLateral,
    Formulario,
    Tarefa,
    Box,
  },
  data() {
    return {
      tarefas: [] as ITarefa[],
      modoEscuro: false,
    };
  },
  methods: {
    salvarTarefa(tarefa: ITarefa) {
      this.tarefas.push(tarefa);
    },
    trocarTema(modoEscuro: boolean) {
      this.modoEscuro = modoEscuro;
    },
  },
  computed: {
    listaVazia(): boolean {
      return this.tarefas.length === 0;
    },
  },
});
</script>

<style>
body {
  background: #cecece;
}
.lista {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  padding: 1.25rem 0;
}

main {
  --bg-primary: #fff;
  --text-primary: #000;
}
main.dark-theme {
  --bg-primary: #2b2d42;
  --text-primary: #ddd;
}

.content {
  background-color: var(--bg-primary);
}
</style>
