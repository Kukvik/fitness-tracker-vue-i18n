<template>
  <div class="language-switcher">
    <button 
      @click="switchLanguage('ru')"
      :class="{ active: currentLocale === 'ru' }"
    >
      🇷🇺 Русский
    </button>
    <button 
      @click="switchLanguage('en')"
      :class="{ active: currentLocale === 'en' }"
    >
      🇺🇸 English
    </button>
  </div>
</template>

<script>
export default {
  name: 'LanguageSwitcher',
  computed: {
    currentLocale() {
      return this.$i18n.locale
    }
  },
  methods: {
    switchLanguage(lang) {
      this.$i18n.locale = lang
      localStorage.setItem('preferred-language', lang)
    }
  },
  mounted() {
    const savedLang = localStorage.getItem('preferred-language')
    if (savedLang) {
      this.$i18n.locale = savedLang
    }
  }
}
</script>

<style scoped>
.language-switcher {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
  justify-content: center;
}

.language-switcher button {
  padding: 8px 16px;
  border: 1px solid #ddd;
  background: white;
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s;
  font-size: 14px;
}

.language-switcher button:hover {
  background: #f5f5f5;
}

.language-switcher button.active {
  background: #42b983;
  color: white;
  border-color: #42b983;
}
</style>