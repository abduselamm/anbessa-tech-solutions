<template>
    <section id="home" class="hero">
        <div class="hero-bg-overlay"></div>
        <div class="container hero-content">
            <div class="hero-text">
                <div class="badge">🦁 Powering Your Digital Kingdom</div>
                <h1>Software Solutions That <span class="gradient-text">Empower Growth</span></h1>
                <p class="lead">
                    We don't just write code; we engineer reliability. From robust ERP systems to seamless e-commerce platforms, Anbessa Tech Solutions is your trusted partner in digital transformation.
                </p>
                <div class="hero-btns">
                    <a href="#services" class="btn-primary">Explore Solutions</a>
                    <a href="#projects" class="btn-secondary">View Our Work</a>
                </div>
                <div class="trust-indicators">
                    <div class="trust-item">
                        <i class="fa-solid fa-check-circle"></i> <span>Reliable Support</span>
                    </div>
                    <div class="trust-item">
                        <i class="fa-solid fa-check-circle"></i> <span>Scalable Architecture</span>
                    </div>
                    <div class="trust-item">
                        <i class="fa-solid fa-check-circle"></i> <span>Proven Track Record</span>
                    </div>
                </div>
            </div>
            <div class="hero-visual">
                <div class="glass-card float-animation">
                    <div class="card-icon"><i class="fa-solid fa-chart-line"></i></div>
                    <h3>Business Growth</h3>
                    <p>Optimized for success</p>
                </div>
                <div class="glass-card float-animation-delayed">
                    <div class="card-icon"><i class="fa-solid fa-shield-halved"></i></div>
                    <h3>Secure Systems</h3>
                    <p>Enterprise grade security</p>
                </div>
            </div>
        </div>
    </section>
</template>

<style scoped>
.hero {
    position: relative;
    padding: 180px 0 100px;
    min-height: 100vh;
    display: flex;
    align-items: center;
    overflow: hidden;
}

.hero-bg-overlay {
    position: absolute;
    top: -50%;
    right: -20%;
    width: 800px;
    height: 800px;
    background: radial-gradient(circle, rgba(123, 44, 191, 0.2) 0%, rgba(10, 10, 10, 0) 70%);
    border-radius: 50%;
    z-index: -1;
}

.hero-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.badge {
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    padding: 8px 16px;
    border-radius: 30px;
    display: inline-block;
    font-size: 0.9rem;
    color: var(--secondary-color);
    margin-bottom: 20px;
}

.hero h1 {
    font-size: 3.5rem;
    line-height: 1.1;
    margin-bottom: 25px;
}

.hero .lead {
    font-size: 1.1rem;
    color: var(--text-muted);
    margin-bottom: 35px;
    max-width: 500px;
}

.trust-indicators {
    margin-top: 40px;
    display: flex;
    gap: 25px;
    flex-wrap: wrap;
}

.trust-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.9rem;
    color: var(--text-muted);
}

.trust-item i {
    color: var(--secondary-color);
}

.hero-visual {
    position: relative;
    height: 400px;
}

.glass-card {
    background: rgba(255, 255, 255, 0.03);
    backdrop-filter: blur(10px);
    border: 1px solid var(--glass-border);
    padding: 25px;
    border-radius: 20px;
    width: 200px;
    position: absolute;
    box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.glass-card:nth-child(1) {
    top: 50px;
    left: 20px;
}

.glass-card:nth-child(2) {
    bottom: 50px;
    right: 20px;
    animation-delay: 1.5s;
}

.card-icon {
    width: 50px;
    height: 50px;
    background: var(--glass-bg);
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    margin-bottom: 15px;
    font-size: 1.2rem;
    color: var(--secondary-color);
}

.glass-card h3 {
    font-size: 1.1rem;
    margin-bottom: 5px;
}

.glass-card p {
    font-size: 0.8rem;
    color: var(--text-muted);
}

/* Animations */
@keyframes float {
    0% { transform: translateY(0); }
    50% { transform: translateY(-20px); }
    100% { transform: translateY(0); }
}

.float-animation {
    animation: float 6s ease-in-out infinite;
}

.float-animation-delayed {
    animation: float 7s ease-in-out infinite 1s;
}

@media (max-width: 968px) {
    .hero-content {
        grid-template-columns: 1fr;
        text-align: center;
    }
    
    .hero h1 {
        font-size: 2.8rem;
    }

    .hero-btns {
        justify-content: center;
        display: flex;
    }

    .trust-indicators {
        justify-content: center;
    }

    .hero-visual {
        display: none;
    }
}
</style>
