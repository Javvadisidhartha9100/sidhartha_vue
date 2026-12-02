
<script>
export default {
  name: "AppHeader",
};
</script>

<template>
  <header class="app-header">
    <div class="header-container">
      <div class="brand">
        <span class="logo">🎓</span>

        <div>
          <h1>StudyTrack</h1>
          <p>Student Assignment Planner</p>
        </div>
      </div>

      <div class="header-right">
        <span>Student Dashboard</span>
      </div>
    </div>
  </header>
</template>

<style scoped>
.app-header {
  background-color: #17243c;
  color: white;
  padding: 20px 30px;
}

.header-container {
  max-width: 1200px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.brand {
  display: flex;
  align-items: center;
  gap: 15px;
}

.logo {
  font-size: 36px;
}

.brand h1 {
  margin: 0;
  font-size: 28px;
  font-weight: 700;
}

.brand p {
  margin: 5px 0 0;
  font-size: 14px;
  color: #cbd5e1;
}

.header-right {
  font-size: 14px;
  color: #e2e8f0;
}

@media (max-width: 600px) {
  .app-header {
    padding: 15px;
  }

  .brand h1 {
    font-size: 24px;
  }

  .header-right {
    display: none;
  }
}
</style>
