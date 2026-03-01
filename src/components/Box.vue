<template>
  <div class="box has-text-weight-bold" :style="estilo">
    <slot></slot>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  name: "Box-Form",
  data() {
    return {
      estilo: {
        backgroundColor: "#faf0ca",
      },
    };
  },
});
</script>

<style scoped>
.box {
  margin: 0 2rem;
  color: #000;
}
.columns {
  color: #000;
}
</style>
