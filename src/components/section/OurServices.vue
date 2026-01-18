<template>
    <section id="services" class="section-padding bg-darker">
        <div class="container">
            <div class="section-header">
                <h2>Our <span class="gradient-text">Expertise</span></h2>
                <p>Comprehensive digital solutions tailored to your unique challenges.</p>
            </div>
            <div class="services-grid">
                <div class="service-card" v-for="service in services" :key="service.title">
                    <i :class="service.icon + ' service-icon'"></i>
                    <h3>{{ service.title }}</h3>
                    <p>{{ service.description }}</p>
                    <ul class="service-list" v-if="service.features">
                        <li v-for="feature in service.features" :key="feature">
                            <i class="fa-solid fa-check"></i> {{ feature }}
                        </li>
                    </ul>
                </div>
            </div>
        </div>
    </section>
</template>

<script setup>
const services = [
    {
        title: "ERP Solutions",
        description: "Streamline your operations with our custom Enterprise Resource Planning systems. Integrated, efficient, and data-driven.",
        icon: "fa-solid fa-network-wired",
        features: ["Inventory Management", "HR & Payroll", "Financial Reporting"]
    },
    {
        title: "Custom Software",
        description: "From concept to deployment, we build tailored software that fits your specific business workflows perfectly.",
        icon: "fa-solid fa-laptop-code"
    },
    {
        title: "E-Commerce",
        description: "Robust online stores that drive sales. Secure payments, intuitive UI, and seamless user experiences.",
        icon: "fa-solid fa-cart-shopping"
    },
    {
        title: "Mobile Apps",
        description: "Native and cross-platform mobile applications that keep you connected with your customers on the go.",
        icon: "fa-solid fa-mobile-screen"
    }
];
</script>

<style scoped>
.services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
}

.service-card {
    background: var(--card-bg);
    padding: 40px;
    border-radius: 20px;
    border: 1px solid var(--glass-border);
    transition: var(--transition);
    position: relative;
    overflow: hidden;
}

.service-card:hover {
    background: linear-gradient(145deg, var(--card-bg), rgba(123, 44, 191, 0.1));
    transform: translateY(-5px);
}

.service-icon {
    font-size: 2.5rem;
    margin-bottom: 25px;
    color: var(--secondary-color);
}

.service-card h3 {
    margin-bottom: 15px;
}

.service-card p {
    color: var(--text-muted);
    font-size: 0.95rem;
    margin-bottom: 20px;
}

.service-list li {
    font-size: 0.9rem;
    color: var(--text-light);
    margin-bottom: 10px;
    display: flex;
    gap: 10px;
    align-items: center;
}

.service-list li i {
    color: var(--primary-color);
    font-size: 0.8rem;
}
</style>
