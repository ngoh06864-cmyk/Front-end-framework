<template>
  <main class="container py-5">
    <section class="card border-0 shadow-sm">
      <div class="card-body p-4 p-md-5">
        <p class="text-primary fw-semibold mb-2">Front End Framework</p>
        <h1 class="display-5 fw-bold mb-3">Giới thiệu về Nuxt.js</h1>
        <p class="lead">
          Nuxt.js là một framework mạnh mẽ cho Vue.js, giúp phát triển ứng dụng
          SSR (Server-Side Rendering) và SPA (Single Page Application) một cách
          dễ dàng.
        </p>
        <p>
          Hãy tìm hiểu thêm về
          <NuxtLink to="/about" class="link-primary">
            so sánh Nuxt.js và Vue.js
          </NuxtLink>
          hoặc các
          <NuxtLink to="/benefits" class="link-primary">
            lợi ích của Nuxt.js
          </NuxtLink>.
        </p>
        <div class="d-flex flex-wrap gap-2 mt-4">
          <NuxtLink to="/about" class="btn btn-primary">
            Xem so sánh
          </NuxtLink>
          <NuxtLink to="/benefits" class="btn btn-outline-primary">
            Xem lợi ích
          </NuxtLink>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
useHead({
  title: 'Giới thiệu Nuxt.js',
  meta: [
    {
      name: 'description',
      content: 'Giới thiệu tổng quan về Nuxt.js và các lợi ích khi sử dụng.'
    }
  ]
})
</script>
