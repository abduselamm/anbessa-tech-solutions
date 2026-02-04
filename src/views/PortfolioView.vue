<template>
    <div class="page-container section-padding">
        <div class="container">
            <div class="section-header text-center">
                <h2>Our <span class="highlight">Work</span></h2>
                <p>Real results for real businesses.</p>
            </div>

            <div class="projects-list">
                <!-- Case Study 1 -->
                <div class="case-study-card">
                    <div class="image-wrapper placeholder-gradient">
                        <span>Pharmedia.et</span>
                    </div>
                    <div class="case-content">
                        <span class="category">E-Commerce / Health</span>
                        <h3>Pharmedia.et</h3>
                        <p class="problem-statement"><strong>Problem:</strong> Fragmented pharmaceutical supply chain leading to stock shortages and inefficient ordering for pharmacies.</p>
                        <p class="solution"><strong>Solution:</strong> A B2B marketplace connecting suppliers directly with pharmacies, featuring real-time inventory tracking and secure payments.</p>
                        <div class="results">
                            <div class="result-badge"><i class="fa-solid fa-arrow-up"></i> 40% Efficiency</div>
                            <div class="result-badge"><i class="fa-solid fa-users"></i> 500+ Users</div>
                        </div>
                    </div>
                </div>

                <!-- Case Study 2 -->
                <div class="case-study-card">
                    <div class="image-wrapper placeholder-gradient">
                        <span>Bereka POS</span>
                    </div>
                    <div class="case-content">
                        <span class="category">FinTech / Retail</span>
                        <h3>Bereka POS</h3>
                        <p class="problem-statement"><strong>Problem:</strong> Internet instability causing sales interruptions for busy retail shops.</p>
                        <p class="solution"><strong>Solution:</strong> An offline-first Point of Sale system that syncs automatically when connection is restored, ensuring zero downtime.</p>
                        <div class="results">
                            <div class="result-badge"><i class="fa-solid fa-check"></i> 100% Uptime</div>
                            <div class="result-badge">Offline Mode</div>
                        </div>
                    </div>
                </div>

                <!-- Case Study 3 -->
                <div class="case-study-card">
                    <div class="image-wrapper placeholder-gradient">
                        <span>Furaat Live Stock</span>
                    </div>
                    <div class="case-content">
                        <span class="category">AgriTech</span>
                        <h3>Furaat Live Stock</h3>
                        <p class="problem-statement"><strong>Problem:</strong> Traditional livestock trading lacked transparency and reach.</p>
                        <p class="solution"><strong>Solution:</strong> A digital platform for livestock management and trading, opening up new markets for farmers.</p>
                        <div class="results">
                            <div class="result-badge"><i class="fa-solid fa-globe"></i> Market Expansion</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.page-container {
    min-height: 80vh;
    padding-top: 100px;
}

.projects-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 40px;
}

.case-study-card {
    background: var(--card-bg);
    border-radius: 20px;
    overflow: hidden;
    border: 1px solid var(--glass-border);
    transition: var(--transition);
}

.case-study-card:hover {
    transform: translateY(-10px);
    border-color: var(--primary-color);
}

.image-wrapper {
    height: 200px;
    background: var(--dark-bg);
    display: flex;
    align-items: center;
    justify-content: center;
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

.case-content {
    padding: 30px;
}

.category {
    font-size: 0.8rem;
    color: var(--secondary-color);
    text-transform: uppercase;
    font-weight: 600;
    display: block;
    margin-bottom: 10px;
}

.case-content h3 {
    margin-bottom: 20px;
}

.case-content p {
    font-size: 0.95rem;
    color: var(--text-muted);
    margin-bottom: 15px;
    line-height: 1.6;
}

.case-content strong {
    color: var(--text-light);
}

.results {
    margin-top: 20px;
    display: flex;
    gap: 15px;
    flex-wrap: wrap;
}

.result-badge {
    background: rgba(123, 44, 191, 0.1);
    border: 1px solid var(--primary-color);
    padding: 5px 12px;
    border-radius: 20px;
    font-size: 0.8rem;
    color: var(--white);
    display: flex;
    align-items: center;
    gap: 5px;
}
</style>
