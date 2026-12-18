<script setup lang="ts">
import { onMounted, ref } from "vue";
import PostComponent from "./Components/PostComponent.vue";
import type { Post } from "./types/post.ts";
import { getPost } from "./services/PostApi.ts";

const titulo = ref("Prueba titulo");
const contenido = ref("Prueba contenido");

const posts = ref<Post[]>();
const loading = ref<boolean>(true);
const error = ref<string | null>(null);

async function loadPost(): Promise<void> {
  loading.value = true;
  error.value = null;

  try{
    posts.value = await getPost();
  } catch(err){
    error.value = err instanceof Error ? err.message : "Error desconocido";
  } finally {
    loading.value = false;
  }
}

onMounted(loadPost());
</script>
<script setup lang="ts"></script>

<template>
  <PostComponent v-for="post in posts" :title="post.title" :body="post.body" />
</template>

<style scoped></style>
