<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const isMenuOpen = ref(false);
const isScrolled = ref(false);

const toggleMenu = () => {
    isMenuOpen.value = !isMenuOpen.value;
};

const handleScroll = () => {
    isScrolled.value = window.scrollY > 50;
};

onMounted(() => {
    window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll);
});
</script>

<template>
    <nav class="navbar" :class="{ scrolled: isScrolled }">
        <div class="container nav-container">
            <a href="#" class="logo">
                <img src="/logo.png" alt="Anbessa Tech Logo" class="logo-img" />
                Anbessa<span class="highlight">Tech</span>
            </a>
            <ul class="nav-links" :class="{ active: isMenuOpen }">
                <li><router-link to="/" @click="isMenuOpen = false">Home</router-link></li>
                <li><router-link to="/about" @click="isMenuOpen = false">About</router-link></li>
                <li><router-link to="/services" @click="isMenuOpen = false">Services</router-link></li>
                <li><a href="#projects" @click="isMenuOpen = false">Portfolio</a></li>
                <li><router-link to="/contact" class="btn-primary" @click="isMenuOpen = false">Get a Quote</router-link></li>
            </ul>
            <div class="menu-toggle" @click="toggleMenu">
                <i class="fa-solid fa-bars"></i>
            </div>
        </div>
    </nav>
</template>

<style scoped>
.navbar {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 20px 0;
    background: rgba(10, 10, 10, 0.8);
    backdrop-filter: blur(10px);
    z-index: 1000;
    border-bottom: 1px solid var(--glass-border);
    transition: all 0.3s ease;
}

.navbar.scrolled {
    background: rgba(10, 10, 10, 0.95);
    box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    padding: 15px 0; 
}

.nav-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo-img {
    height: 40px; 
    width: auto;
}

.nav-links {
    display: flex;
    gap: 30px;
    align-items: center;
}

.nav-links a {
    font-weight: 500;
    font-size: 0.95rem;
}

.nav-links a:not(.btn-primary):hover {
    color: var(--secondary-color);
}

.menu-toggle {
    display: none;
    font-size: 1.5rem;
    color: var(--white);
    cursor: pointer;
}

@media (max-width: 768px) {
    .nav-links {
        display: none;
    }
    
    .nav-links.active {
        display: flex;
        flex-direction: column;
        position: absolute;
        top: 70px;
        left: 0;
        width: 100%;
        background: #0a0a0a;
        padding: 20px;
        border-bottom: 1px solid var(--glass-border);
    }

    .menu-toggle {
        display: block;
    }
}
</style>
