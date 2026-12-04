<script setup lang="ts">
import type { Post } from '~/interfaces/post.interface';

const API_URL = useAPI();

const route = useRoute();
const postId = computed(() => {
    return route?.params.id;
});
const { data } = await useFetch<Post>(API_URL + '/posts/' + postId.value);

const post = computed(() => {
    return data?.value;
});

useSeoMeta({
    title: post.value?.title,
    description: post.value?.content.slice(0, 100),
})
</script>

<template>
    <PostCard :post="post" :full="true" />
</template>

<style scoped></style>
