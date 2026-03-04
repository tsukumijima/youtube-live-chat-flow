<template>
  <div class="filter-section">
    Filter Messages by
    <a href="#" @click.prevent="handleClickLink">
      Chat Filter for YouTube Live
    </a>
  </div>
</template>

<script lang="ts">
import { defineComponent } from '@vue/composition-api'

export default defineComponent({
  setup() {
    const handleClickLink = () => {
      window.open(
        'https://chromewebstore.google.com/detail/chat-filter-for-youtube-l/jalcplhakmckbmlbidmbmpaegcpbejog'
      )
    }

    return {
      handleClickLink,
    }
  },
})
</script>
