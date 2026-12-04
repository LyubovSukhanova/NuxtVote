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
    title: `Редактирование поста - ${post.value?.title}`,
    description: `Здесь можно отредактировать пост - ${post.value?.content}`,
})
</script>

<template>
    <div>Edit post</div>
</template>
