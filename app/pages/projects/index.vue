<script setup lang="ts">
const { data: page } = await useAsyncData('projects-page', () => {
  return queryCollection('pages').path('/projects').first()
})
if (!page.value) {
  throw createError({
    statusCode: 404,
    statusMessage: 'Page not found',
    fatal: true
  })
}

const { data: projects } = await useAsyncData('projects', () => {
  return queryCollection('projects').all()
})

// Extract a numeric year for sorting (handles strings like "2025" or "2020 - Present")
function extractYear(date: unknown): number {
  if (typeof date === 'string') {
    const m = date.trim().match(/^(\d{4})/)
    if (m) return Number(m[1])
    const d = new Date(date)
    if (!isNaN(d.getTime())) return d.getFullYear()
    return 0
  }
  if (date instanceof Date && !isNaN(date.getTime())) return date.getFullYear()
  return 0
}

function projectHref(project: { slug?: string, url?: string }) {
  return project.slug ? `/projects/${project.slug}` : (project.url || undefined)
}

const sortedProjects = computed(() => {
  const order = page.value?.order || []
  const rank = (p: { stem?: string }) => {
    const idx = order.indexOf(p.stem?.split('/').pop() ?? '')
    return idx === -1 ? order.length : idx
  }

  return (projects.value || []).slice().sort((a: any, b: any) => {
    return rank(a) - rank(b) || extractYear(b.date) - extractYear(a.date)
  })
})

const { global } = useAppConfig()

useSeoMeta({
  title: page.value?.seo?.title || page.value?.title,
  ogTitle: page.value?.seo?.title || page.value?.title,
  description: page.value?.seo?.description || page.value?.description,
  ogDescription: page.value?.seo?.description || page.value?.description
})
</script>

<template>
  <UPage v-if="page">
    <UPageHero
      :title="page.title"
      :description="page.description"
      :links="page.links"
      :ui="{
        title: '!mx-0 text-left text-xl sm:text-5xl lg:text-5xl',
        description: '!mx-0 text-left text-md md:text-base',
        links: 'justify-start'
      }"
    >
      <template #links>
        <div
          v-if="page.links"
          class="flex items-center gap-2"
        >
          <UButton
            :label="page.links[0]?.label"
            :to="global.meetingLink"
            v-bind="page.links[0]"
          />
          <UButton
            :to="`mailto:${global.email}`"
            v-bind="page.links[1]"
          />
        </div>
      </template>
    </UPageHero>
    <UPageSection
      :ui="{
        container: '!pt-0'
      }"
    >
      <Motion
        v-for="(project, index) in sortedProjects"
        :key="project.title"
        :initial="{ opacity: 0, transform: 'translateY(16px)' }"
        :while-in-view="{ opacity: 1, transform: 'translateY(0)' }"
        :transition="{ duration: 0.75 }"
        :in-view-options="{ once: true, amount: 0.2 }"
      >
        <UPageCard
          :title="project.title"
          :description="project.description"
          :to="projectHref(project)"
          orientation="horizontal"
          variant="naked"
          :reverse="index % 2 === 1"
          class="group"
          :ui="{
            wrapper: 'max-sm:order-last'
          }"
        >
          <template #leading>
            <div class="flex flex-wrap items-center gap-2">
              <span class="text-sm text-muted">
                {{ extractYear(project.date) }}
              </span>
              <UBadge
                v-if="project.award"
                color="warning"
                variant="subtle"
                size="sm"
                icon="i-lucide-trophy"
                :label="project.award"
              />
            </div>
          </template>
          <template #footer>
            <span
              v-if="project.slug"
              class="text-sm text-primary flex items-center"
            >
              View Project
              <UIcon
                name="i-lucide-arrow-right"
                class="size-4 text-primary opacity-0 transition-all group-hover:translate-x-1 group-hover:opacity-100 motion-reduce:transition-none motion-reduce:opacity-100"
              />
            </span>
            <ULink
              v-else-if="project.url"
              :to="project.url"
              class="text-sm text-primary flex items-center"
            >
              View Project
              <UIcon
                name="i-lucide-arrow-right"
                class="size-4 text-primary opacity-0 transition-all group-hover:translate-x-1 group-hover:opacity-100 motion-reduce:transition-none motion-reduce:opacity-100"
              />
            </ULink>
          </template>
          <img
            :src="project.image"
            :alt="project.imageAlt || project.title"
            class="object-cover h-48 w-full rounded-lg"
          >
        </UPageCard>
      </Motion>
    </UPageSection>
  </UPage>
</template>
