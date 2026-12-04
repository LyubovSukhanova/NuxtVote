<script setup lang="ts">
import type { Post } from '~/interfaces/post.interface';

definePageMeta({
    middleware: "auth"
});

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
    title: `Добавление поста - ${post.value?.id}`,
    description: 'Это страница добавления нового только что созданного поста',
})
</script>

<template>
    <div>Add post</div>
</template>
