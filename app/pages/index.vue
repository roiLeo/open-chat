<template>
  <UDashboardPanel id="home" :ui="{ body: 'p-0 sm:p-0' }">
    <template #header>
      <DashboardNavbar :collapsed="collapsed" />
    </template>

    <template #body>
      <UContainer class="flex-1 flex flex-col justify-end gap-4 sm:gap-6 py-12 sm:py-16">
        <div>
          <h1 class="text-3xl sm:text-4xl text-highlighted font-bold">
            Hello there!
          </h1>
          <div class="text-xl sm:text-2xl text-muted">
            How can I help you today?
          </div>
        </div>

        <div class="flex flex-wrap gap-2">
          <UButton
            v-for="quickChat in quickChats"
            :key="quickChat.label"
            :icon="quickChat.icon"
            :label="quickChat.label"
            size="sm"
            color="neutral"
            variant="outline"
            class="rounded-full"
            @click="createChat(quickChat.label)"
          />
        </div>
        <UChatPrompt
          v-model="input"
          :rows="3"
          :status="loading ? 'streaming' : 'ready'"
          class="[view-transition-name:chat-prompt]"
          variant="subtle"
          @submit="onSubmit"
        >
          <template #footer>
            <div class="flex items-center justify-between w-full">
              <div>
                <UFileUpload variant="button" color="neutral" icon="i-lucide-paperclip" />
              </div>
              <div class="flex items-center gap-2">
                <ModelSelect v-model="model" />
                <UChatPromptSubmit color="neutral" variant="subtle" />
              </div>
            </div>
          </template>
        </UChatPrompt>
      </UContainer>
    </template>
  </UDashboardPanel>
</template>

<script setup lang="ts">
const { model } = useModels()

const input = ref('')
const loading = ref(false)

const collapsed = computed(() => Boolean(useAttrs().collapsed))

async function createChat(prompt: string) {
  input.value = prompt
  loading.value = true
  const chat = await $fetch('/api/chats', {
    method: 'POST',
    body: { input: prompt }
  })

  refreshNuxtData('chats')
  navigateTo(`/chat/${chat?.id}`)
}

function onSubmit() {
  createChat(input.value)
}

const quickChats = [
  { label: 'What\'s a simple recipe I can make with chicken, rice, and whatever vegetables?' },
  { label: 'Can you explain quantum entanglement like I\'m 12?' },
  { label: 'Help me write a polite email declining a meeting' },
  { label: 'What are some good book recommendations?' },
  { label: 'What\'s the difference between affect and effect?' }
]
</script>
