<template>
  <div>
    <h1 class="catalog_page_title">
      Каталог
    </h1>
    <div v-if="status === 'pending' && currentPage.value === 1" class="loading">
      Загрузка...
    </div>
    <div v-else-if="error" class="error">
      Ошибка: {{ error.message }}
    </div>
    <div v-else-if="allProducts.length > 0" class="catalog_cards-block">
      <div class="catalog_cards">
        <Card
          v-for="product in allProducts"
          :key="product.id"
          :product="product"
        />
      </div>
      <div v-if="status === 'pending' && currentPage.value > 1" class="loading-more">
        Загрузка...
      </div>
      <div v-if="status === 'error' && currentPage.value > 1" class="loading-more">
        <p class="error">Произошла ошибка, попробуйте позже</p>
        <div class="show_more_block">
        <button @click="showMoreProducts" class="btn_show_more">Показать еще</button>
      </div>
      </div>
      <div v-else-if="hasMoreProducts" class="show_more_block">
        <button @click="showMoreProducts" class="btn_show_more">Показать еще</button>
      </div>
    </div>
    <div v-else class="empty">
      Товары не найдены
    </div>
  </div>
</template>

<script setup>
const currentPage = ref(1)
const allProducts = ref([])
const totalPages = ref(1)
const hasMoreProducts = ref(true)

const { data, status, error, refresh } = await useAsyncData(
  'products',
  () => $fetch(`https://test-task-api.tapir.ws/products?page=${currentPage.value}`)
)

// Когда данные загружены, добавляем их к общему списку
watchEffect(() => {
  if (data.value) {
    if (data.value.products) {
      allProducts.value = [...allProducts.value, ...data.value.products]
      totalPages.value = data.value.totalPages || 1
    } else if (Array.isArray(data.value)) {
      allProducts.value = [...allProducts.value, ...data.value]
    }
    
    hasMoreProducts.value = currentPage.value < totalPages.value
  }
})

const showMoreProducts = async (event) => {
  // Предотвращаем стандартное поведение кнопки
  event.preventDefault()
  
  // Увеличиваем страницу и загружаем новые товары
  currentPage.value = currentPage.value + 1
  await refresh()
}
</script>

<style>
.catalog_page_title {
  text-transform: uppercase;
  text-align: center;
  font-size: 2.5rem;
  padding: 4rem 0;
}

.catalog_cards {
  padding: 1rem 2rem;
  display: grid;
  box-sizing: border-box;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
}
@media (max-width: 1200px) {
  .catalog_cards {
  grid-template-columns: repeat(3, 1fr);
  }
}
@media (max-width: 760px) {
  .catalog_cards {
  grid-template-columns: repeat(2, 1fr);
  padding: 1rem;
}
}
.show_more_block {
  display: flex;
  padding: 5rem 0;
  justify-content: center;
}

.btn_show_more {
  border: 1px solid black;
  padding: 0.5rem 1rem;
  cursor: pointer;
  background: white;
  transition: all 0.3s ease;
}

.btn_show_more:hover {
  background: black;
  color: white;
}

.loading, .error, .empty, .loading-more {
  text-align: center;
  padding: 2rem;
  font-size: 1.2rem;
}

.loading-more {
  padding: 2rem 0;
}

.error {
  color: red;
}
</style>
