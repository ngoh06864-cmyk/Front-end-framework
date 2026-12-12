<template>
  <main class="container py-5">
    <section class="card border-0 shadow-sm">
      <div class="card-body p-4 p-md-5">
        <h1 class="mb-4">Lợi ích khi sử dụng Nuxt.js</h1>
        <ul class="list-group list-group-flush mb-4">
          <li class="list-group-item">
            Hỗ trợ SSR và CSR cho hiệu suất tối ưu.
          </li>
          <li class="list-group-item">
            Quản lý routing tự động thông qua hệ thống Pages.
          </li>
          <li class="list-group-item">
            Tích hợp dễ dàng với Pinia cho quản lý trạng thái.
          </li>
          <li class="list-group-item">
            Hỗ trợ SEO tốt hơn nhờ SSR.
          </li>
          <li class="list-group-item">
            Quản lý cấu hình đơn giản với các modules có sẵn.
          </li>
        </ul>
        <div class="d-flex flex-wrap gap-2">
          <NuxtLink to="/" class="btn btn-primary">
            Trở về trang chính
          </NuxtLink>
          <NuxtLink to="/about" class="btn btn-outline-primary">
            Xem so sánh với Vue.js
          </NuxtLink>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
useHead({
  title: 'Lợi ích của Nuxt.js',
  meta: [
    {
      name: 'description',
      content: 'Các lợi ích nổi bật của Nuxt.js trong phát triển ứng dụng web.'
    }
  ]
})
</script>
