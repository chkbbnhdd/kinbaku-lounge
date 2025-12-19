<script lang="ts" setup>
const { awesome } = useAppConfig()
definePageMeta({ layout: 'page' })
useHead({ titleTemplate: '', title: awesome?.name || 'Kinbaku Lounge' })
</script>

<template>
  <LayoutPageWrapper class="flex-1 flex">
    <LayoutPageSection class="flex-1 flex">
      <div class="flex-1 flex flex-col items-center justify-center">
        <h1 class="text-center mt-4 text-white text-7xl">
          <span>Welcome</span>
        </h1>

        <div class="flex space-x-4 ml-2 mt-8 justify-center md:justify-start">
          <AwesomeButton
            size="lg"
            text="Close"
            to="/"
            class="font-extrabold bg-red-700 border-red-200 hover:bg-red-400"
          />
        </div>
      </div>
      <div class="top-0 left-0 absolute w-screen">
        <div class="absolute right-0 top-0 w-1/4 h-screen py-10 pt-12 z-0 flex">
          <div
            class="flex-1 rounded-l-9xl bg-gradient-to-l from-blue-600/10"
          ></div>
        </div>
        <div class="absolute left-0 top-0 w-1/4 h-screen py-10 pt-12 z-0 flex">
          <div
            class="flex-1 rounded-r-9xl bg-gradient-to-r from-green-600/10"
          ></div>
        </div>
      </div>
    </LayoutPageSection>
  </LayoutPageWrapper>
</template>
