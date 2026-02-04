<template>
    <div class="page-container section-padding">
        <div class="container">
            <div class="section-header text-center">
                <h2>Tech <span class="gradient-text">Insights</span></h2>
                <p>Trends, tips, and industry news.</p>
            </div>

            <div class="blog-grid">
                <!-- Blog Post 1 -->
                <div class="blog-card">
                    <div class="blog-img placeholder-gradient">
                        <span>Digital Transformation</span>
                    </div>
                    <div class="blog-content">
                        <span class="date">Oct 12, 2024</span>
                        <h3>Why Digital Transformation is No Longer Optional</h3>
                        <p>In today's fast-paced market, sticking to analog processes is a risk you can't afford...</p>
                        <a href="#" class="read-more">Read More <i class="fa-solid fa-arrow-right"></i></a>
                    </div>
                </div>

                <!-- Blog Post 2 -->
                <div class="blog-card">
                    <div class="blog-img placeholder-gradient">
                        <span>Cloud Security</span>
                    </div>
                    <div class="blog-content">
                        <span class="date">Sep 28, 2024</span>
                        <h3>Top 5 Cloud Security Best Practices for 2025</h3>
                        <p>Protecting your data in the cloud requires a proactive approach. Here are the essentials...</p>
                        <a href="#" class="read-more">Read More <i class="fa-solid fa-arrow-right"></i></a>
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

.blog-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 30px;
}

.blog-card {
    background: var(--card-bg);
    border-radius: 20px;
    overflow: hidden;
    border: 1px solid var(--glass-border);
    transition: var(--transition);
}

.blog-card:hover {
    transform: translateY(-5px);
}

.blog-img {
    height: 200px;
    background: var(--dark-bg);
    display: flex;
    align-items: center;
    justify-content: center;
}

.placeholder-gradient {
    background: linear-gradient(135deg, #1f1f1f, #0d0d0d);
    width: 100%;
    height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
}

.placeholder-gradient span {
    color: rgba(255,255,255,0.1);
    font-weight: 700;
}

.blog-content {
    padding: 25px;
}

.date {
    font-size: 0.8rem;
    color: var(--text-muted);
    margin-bottom: 10px;
    display: block;
}

.blog-content h3 {
    margin-bottom: 15px;
    font-size: 1.3rem;
    line-height: 1.4;
}

.blog-content p {
    color: var(--text-muted);
    font-size: 0.95rem;
    margin-bottom: 20px;
}

.read-more {
    color: var(--secondary-color);
    font-weight: 600;
    font-size: 0.9rem;
}
</style>
