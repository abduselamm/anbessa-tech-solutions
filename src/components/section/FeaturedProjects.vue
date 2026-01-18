<template>
    <section id="projects" class="section-padding">
        <div class="container">
            <div class="section-header">
                <h2>Featured <span class="highlight">Projects</span></h2>
                <p>A glimpse into what we've built.</p>
            </div>
            <div class="projects-grid">
                <div class="project-card" v-for="project in projects" :key="project.title">
                    <div class="project-image placeholder-gradient">
                        <span>{{ project.title }}</span>
                    </div>
                    <div class="project-info">
                        <span class="category">{{ project.category }}</span>
                        <h3>{{ project.title }}</h3>
                        <p>{{ project.description }}</p>
                        <a href="#" class="btn-link">View Case Study <i class="fa-solid fa-arrow-right"></i></a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>
const projects = [
    {
        title: "Pharmedia.et",
        category: "E-Commerce / Health",
        description: "A comprehensive digital marketplace for pharmaceutical products, connecting suppliers with pharmacies."
    },
    {
        title: "Bereka POS",
        category: "FinTech / Retail",
        description: "A state-of-the-art Point of Sale system designed for high-volume retail environments with offline capabilities."
    },
    {
        title: "Furaat Live Stock",
        category: "AgriTech",
        description: "An innovative platform for livestock management and trading, modernizing conventional agricultural trade."
    }
];
</script>

<style scoped>
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
    gap: 40px;
}

.project-card {
    background: var(--card-bg);
    border-radius: 20px;
    overflow: hidden;
    border: 1px solid var(--glass-border);
    transition: var(--transition);
}

.project-card:hover {
    transform: translateY(-10px);
}

.project-image {
    height: 250px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    background: linear-gradient(45deg, #1a1a1a, #2a2a2a);
}

.placeholder-gradient {
    background: linear-gradient(135deg, #2d004d, #141414);
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
}

.placeholder-gradient span {
    font-size: 1.5rem;
    font-weight: 700;
    color: rgba(255,255,255,0.2);
}

.project-info {
    padding: 30px;
}

.category {
    font-size: 0.8rem;
    color: var(--secondary-color);
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: 600;
    margin-bottom: 10px;
    display: block;
}

.project-info h3 {
    font-size: 1.4rem;
    margin-bottom: 15px;
}

.project-info p {
    color: var(--text-muted);
    margin-bottom: 20px;
    font-size: 0.95rem;
}

.btn-link {
    color: var(--primary-color);
    font-weight: 600;
    font-size: 0.9rem;
    display: flex;
    align-items: center;
    gap: 8px;
}

.btn-link:hover {
    gap: 12px;
}
</style>
