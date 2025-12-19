<script lang="ts" setup>
const { awesome } = useAppConfig()
definePageMeta({ layout: 'page' })
useHead({ titleTemplate: '', title: awesome?.name || 'Kinbaku Lounge' })
</script>

<template>
  <AwesomeWelcome :with-alert="true" />
</template>
