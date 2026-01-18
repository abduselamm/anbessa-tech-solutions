<script setup>
import TheNavbar from './components/TheNavbar.vue';
import TheHero from './components/TheHero.vue';
import OurServices from './components/section/OurServices.vue';
import FeaturedProjects from './components/section/FeaturedProjects.vue';
import TheFooter from './components/TheFooter.vue';

// Trust/About section is simple enough to be inline or separate, 
// for now let's keep the About/Trust section inline or make a small component if complex.
// The original plan had "Why Choose Us" in HTML. I'll add it here or make a simple component.
// Let's make it inline for simplicity as it's static content.
</script>

<template>
  <TheNavbar />
  
  <main>
    <TheHero />

    <!-- Trust/Why Us Section -->
    <section id="about" class="section-padding trust-section">
        <div class="container">
            <div class="section-header text-center">
                <h2>Why Leading Businesses Trust <span class="highlight">Anbessa</span></h2>
                <p>We deliver more than software; we deliver peace of mind.</p>
            </div>
            <div class="features-grid">
                <div class="feature-card">
                    <div class="icon-box"><i class="fa-solid fa-brain"></i></div>
                    <h3>Expertise</h3>
                    <p>Our team consists of industry veterans specializing in complex ERP and custom software architectures.</p>
                </div>
                <div class="feature-card">
                    <div class="icon-box"><i class="fa-solid fa-handshake"></i></div>
                    <h3>Partnership</h3>
                    <p>We work alongside you. Your success is our metric for performance. We are in it for the long haul.</p>
                </div>
                <div class="feature-card">
                    <div class="icon-box"><i class="fa-solid fa-rocket"></i></div>
                    <h3>Innovation</h3>
                    <p>Leveraging the latest tech stacks to ensure your solution is future-proof and competitive.</p>
                </div>
            </div>
        </div>
    </section>

    <OurServices />
    <FeaturedProjects />
    
    <!-- Testimonials Section -->
    <section class="section-padding bg-darker">
        <div class="container text-center">
            <div class="section-header">
                <h2>Client <span class="gradient-text">Testimonials</span></h2>
            </div>
            <div class="testimonial-slider">
                <div class="testimonial-card">
                    <div class="stars">★★★★★</div>
                    <p>"Anbessa Tech transformed how we handle our inventory. Their ERP solution is intuitive and powerful. Highly recommended!"</p>
                    <div class="client-info">
                        <h4>Abebe K.</h4>
                        <span>CEO, Major Retailer</span>
                    </div>
                </div>
            </div>
        </div>
    </section>
  </main>

  <TheFooter />
</template>

<style scoped>
/* Inline styles for the specific sections we kept here */
.trust-section {
    /* specific styles if needed */
}

.features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}

.feature-card {
    background: var(--card-bg);
    padding: 40px 30px;
    border-radius: 20px;
    border: 1px solid var(--glass-border);
    transition: var(--transition);
}

.feature-card:hover {
    border-color: var(--primary-color);
    transform: translateY(-5px);
}

.icon-box {
    width: 60px;
    height: 60px;
    background: linear-gradient(135deg, rgba(123, 44, 191, 0.1), rgba(123, 44, 191, 0.05));
    color: var(--primary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    border-radius: 15px;
    margin-bottom: 25px;
}

.feature-card h3 {
    margin-bottom: 15px;
}

.feature-card p {
    color: var(--text-muted);
}

/* Testimonials */
.testimonial-card {
    background: var(--glass-bg);
    padding: 40px;
    border-radius: 20px;
    border: 1px solid var(--glass-border);
    max-width: 800px;
    margin: 0 auto;
}

.stars {
    color: var(--secondary-color);
    font-size: 1.2rem;
    margin-bottom: 20px;
}

.testimonial-card p {
    font-size: 1.1rem;
    font-style: italic;
    margin-bottom: 30px;
}

.client-info h4 {
    color: var(--white);
    margin-bottom: 5px;
}

.client-info span {
    color: var(--text-muted);
    font-size: 0.9rem;
}
</style>
