<template>
    <div class="page-container section-padding">
        <div class="container">
            <div class="section-header text-center">
                <h2>Our <span class="gradient-text">Services</span></h2>
                <p>Comprehensive digital solutions tailored to your unique challenges.</p>
            </div>

            <div class="services-list">
                <!-- ERP Solutions -->
                <div class="service-detail-card reverse">
                    <div class="service-text">
                        <div class="service-icon-lg"><i class="fa-solid fa-network-wired"></i></div>
                        <h3>ERP & Business Software</h3>
                        <p>
                            We build robust Enterprise Resource Planning (ERP) systems that integrate all facets of your operation—from inventory and supply chain to HR and finance.
                        </p>
                        <h4>Key Benefits:</h4>
                        <ul class="benefit-list">
                            <li><i class="fa-solid fa-check"></i> <strong>Centralized Data:</strong> Single source of truth for all departments.</li>
                            <li><i class="fa-solid fa-check"></i> <strong>Automation:</strong> Reduce manual entry and errors.</li>
                            <li><i class="fa-solid fa-check"></i> <strong>Real-time Reporting:</strong> Make data-driven decisions instantly.</li>
                        </ul>
                    </div>
                    <div class="service-visual">
                         <!-- Placeholder for abstract ERP visualization -->
                        <div class="visual-box">
                            <i class="fa-solid fa-server"></i>
                        </div>
                    </div>
                </div>

                <!-- Web & App Dev -->
                <div class="service-detail-card">
                    <div class="service-text">
                        <div class="service-icon-lg"><i class="fa-solid fa-mobile-screen"></i></div>
                        <h3>Web & Mobile Development</h3>
                        <p>
                            Create engaging customer experiences with our custom web and mobile applications. We use modern frameworks (Vue, React, Flutter) to build fast, responsive, and scalable apps.
                        </p>
                        <h4>Capabilities:</h4>
                        <ul class="benefit-list">
                            <li><i class="fa-solid fa-check"></i> <strong>E-Commerce Platforms:</strong> Like Pharmedia.et</li>
                            <li><i class="fa-solid fa-check"></i> <strong>Progressive Web Apps (PWA)</strong></li>
                            <li><i class="fa-solid fa-check"></i> <strong>iOS & Android Native Apps</strong></li>
                        </ul>
                    </div>
                    <div class="service-visual">
                        <div class="visual-box">
                            <i class="fa-solid fa-laptop-code"></i>
                        </div>
                    </div>
                </div>

                <!-- IT Infrastructure -->
                <div class="service-detail-card reverse">
                    <div class="service-text">
                        <div class="service-icon-lg"><i class="fa-solid fa-cloud"></i></div>
                        <h3>IT Infrastructure & Cloud</h3>
                        <p>
                             Move your business to the cloud or optimize your existing on-premise setup. We ensure your infrastructure is secure, scalable, and cost-effective.
                        </p>
                        <h4>Solutions:</h4>
                        <ul class="benefit-list">
                            <li><i class="fa-solid fa-check"></i> <strong>Cloud Migration (AWS, Azure)</strong></li>
                            <li><i class="fa-solid fa-check"></i> <strong>Network Setup & Security</strong></li>
                            <li><i class="fa-solid fa-check"></i> <strong>Data Backup & Recovery</strong></li>
                        </ul>
                    </div>
                    <div class="service-visual">
                        <div class="visual-box">
                            <i class="fa-solid fa-database"></i>
                        </div>
                    </div>
                </div>
            </div>
            
            <div class="cta-section text-center">
                <h3>Ready to upgrade your technology?</h3>
                <router-link to="/contact" class="btn-primary">Book a Free Consultation</router-link>
            </div>
        </div>
    </div>
</template>

<style scoped>
.page-container {
    min-height: 80vh;
    padding-top: 100px;
}

.services-list {
    display: flex;
    flex-direction: column;
    gap: 80px;
    margin-bottom: 80px;
}

.service-detail-card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
    background: var(--card-bg);
    padding: 50px;
    border-radius: 30px;
    border: 1px solid var(--glass-border);
}

.service-detail-card.reverse {
    direction: rtl; /* simple trick for reversing grid, reset text direction below */
}

.service-detail-card.reverse .service-text, 
.service-detail-card.reverse .service-visual {
    direction: ltr; 
}

.service-icon-lg {
    font-size: 3rem;
    color: var(--secondary-color);
    margin-bottom: 20px;
}

.service-text h3 {
    font-size: 2rem;
    margin-bottom: 20px;
}

.service-text p {
    color: var(--text-muted);
    font-size: 1.1rem;
    margin-bottom: 30px;
    line-height: 1.7;
}

.benefit-list li {
    margin-bottom: 12px;
    color: var(--text-light);
    display: flex;
    gap: 10px;
    align-items: center;
}

.benefit-list li i {
    color: var(--primary-color);
}

.service-visual {
    display: flex;
    justify-content: center;
    align-items: center;
}

.visual-box {
    width: 200px;
    height: 200px;
    background: var(--glass-bg);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 5rem;
    color: rgba(255,255,255,0.1);
    border: 1px solid var(--glass-border);
    box-shadow: 0 0 40px rgba(123, 44, 191, 0.2);
}

.cta-section {
    background: linear-gradient(135deg, rgba(123, 44, 191, 0.2), rgba(10, 10, 10, 0));
    padding: 60px;
    border-radius: 30px;
    border: 1px solid var(--primary-color);
}

.cta-section h3 {
    font-size: 2rem;
    margin-bottom: 30px;
}

@media (max-width: 968px) {
    .service-detail-card, .service-detail-card.reverse {
        grid-template-columns: 1fr;
        direction: ltr; /* Reset visual flow on mobile */
    }
    
    .service-visual {
        margin-top: 30px;
    }
}
</style>
