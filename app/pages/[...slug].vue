<template>
  <div class="slug-page w-full text-base mx-auto p-(--md)">
    <ContentRenderer v-if="page" :value="page" />
  </div>
  <section-footer />
</template>

<script lang="ts" setup>
const route = useRoute()
const path = computed(() => `/${(route.params.slug as string[]).join('/')}`)

const { data: page } = await useAsyncData(
  () => `content-${path.value}`,
  () => queryCollection('content').path(path.value).first()
)

if (!page.value) {
  await navigateTo('/', { redirectCode: 302 })
}

useSeoMeta({
  title: () => page.value?.title ?? 'STR Drones',
  description: () => page.value?.description,
  ogTitle: () => page.value?.title,
  ogDescription: () => page.value?.description,
})
</script>

<style lang="scss" src="~/assets/css/slug-page.scss"></style>
