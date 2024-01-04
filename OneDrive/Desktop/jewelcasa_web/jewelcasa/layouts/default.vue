<script lang="ts" setup>
import LayoutHeader from '~/components/Layouts/LayoutHeader.vue';
import LayoutFooter from '~/components/Layouts/LayoutFooter.vue';
import LayoutSidebar from '~/components/Layouts/Sidebar/LayoutSidebar.vue';
import SecondSidebar from './SecondSidebar.vue';
</script>
<template>
  <div id="app">
    <LayoutSidebar></LayoutSidebar>

      <div id="main">
          <LayoutHeader></LayoutHeader>
          <slot/>
          <LayoutFooter></LayoutFooter>
      </div>
  </div>
</template>