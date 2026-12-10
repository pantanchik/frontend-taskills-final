<script setup lang="ts">
import { ref } from 'vue'
import { RouterLink } from 'vue-router'

const menuOpen = ref(false)

const navigation = [
  { label: 'Главная', to: '/' },
  { label: 'Сотрудники', to: '/employees' },
  { label: 'График отпусков', to: '/vacations' },
  { label: 'Документы', to: '/documents' },
  { label: 'Справка', to: '/reference' },
]

function closeMenu() {
  menuOpen.value = false
}
</script>

<template>
  <header class="site-header">
    <div class="header-top">
      <RouterLink class="brand" to="/" aria-label="Taskills — главная" @click="closeMenu">
        <span class="brand-mark" aria-hidden="true">
          <span class="brand-mark__tile"></span>
          <span class="brand-mark__letter">t</span>
        </span>
        <span class="brand-name">taskills</span>
      </RouterLink>

      <div class="header-utilities">
        <a class="utility-pill utility-pill--muted" href="mailto:help@company.example">
          <span>Центр поддержки</span>
        </a>
        <a class="utility-pill" href="mailto:help@company.example">Написать нам</a>
        <RouterLink class="utility-pill utility-pill--green" to="/employees">
          Найти коллегу
        </RouterLink>
      </div>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-label="Открыть меню"
        @click="menuOpen = !menuOpen"
      >
        <span></span><span></span>
      </button>
    </div>

    <nav
      class="navigation-wrap"
      :class="{ 'navigation-wrap--open': menuOpen }"
      aria-label="Основная навигация"
    >
      <RouterLink
        v-for="item in navigation"
        :key="item.to"
        :to="item.to"
        class="navigation-link"
        exact-active-class="navigation-link--active"
        @click="closeMenu"
      >
        {{ item.label }}
      </RouterLink>
    </nav>
  </header>
</template>

<style scoped lang="scss" src="./AppHeader.scss"></style>
