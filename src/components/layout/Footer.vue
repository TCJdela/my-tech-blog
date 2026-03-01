<template>
  <footer class="footer">
    <div class="footer-container">
      <p class="copyright">© 2024 MyTechBlog. All rights reserved.</p>
      <div class="links">
        <a href="#" class="link">GitHub</a>
        <a href="#" class="link">LinkedIn</a>
      </div>
    </div>
  </footer>
</template>

<style scoped lang="scss">
.footer {
  background-color: #fff;
  border-top: 1px solid var(--color-border);
  padding: 40px 0;
  margin-top: auto;
}

.footer-container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
}

.copyright {
  color: var(--color-text-tertiary);
  font-size: 14px;
}

.links {
  display: flex;
  gap: 24px;
}

.link {
  color: var(--color-text-secondary);
  font-size: 14px;
  
  &:hover {
    color: var(--color-primary);
  }
}
</style>
