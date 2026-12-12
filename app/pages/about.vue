<template>
  <main class="container py-5">
    <section>
      <h1 class="mb-4">So sánh Nuxt.js và Vue.js</h1>
      <div class="table-responsive shadow-sm rounded">
        <table class="table table-striped table-hover mb-0">
          <thead class="table-dark">
            <tr>
              <th scope="col">Tiêu chí</th>
              <th scope="col">Nuxt.js</th>
              <th scope="col">Vue.js</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Rendering</td>
              <td>SSR (Server-Side Rendering)</td>
              <td>CSR (Client-Side Rendering)</td>
            </tr>
            <tr>
              <td>Routing</td>
              <td>Tự động thông qua Pages</td>
              <td>Cần cấu hình thủ công</td>
            </tr>
            <tr>
              <td>Quản lý trạng thái</td>
              <td>Tích hợp dễ dàng với Pinia</td>
              <td>Cần cấu hình thêm</td>
            </tr>
          </tbody>
        </table>
      </div>
      <div class="d-flex flex-wrap gap-2 mt-4">
        <NuxtLink to="/" class="btn btn-primary">
          Trở về trang chính
        </NuxtLink>
        <NuxtLink to="/benefits" class="btn btn-outline-primary">
          Xem lợi ích
        </NuxtLink>
      </div>
    </section>
  </main>
</template>

<script setup lang="ts">
useHead({
  title: 'So sánh Nuxt.js và Vue.js',
  meta: [
    {
      name: 'description',
      content: 'Bảng so sánh các tính năng chính giữa Nuxt.js và Vue.js.'
    }
  ]
})
</script>
