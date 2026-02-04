<template>
    <div class="page-container section-padding">
        <div class="container">
            <div class="section-header text-center">
                <h2>About <span class="highlight">Anbessa Tech</span></h2>
                <p>Engineering the future of Ethiopian Business.</p>
            </div>
            
            <div class="about-content">
                <div class="story-section">
                    <h3>Our Story</h3>
                    <p>
                        Founded with a vision to revolutionize the Ethiopian digital landscape, Anbessa Tech Solutions started as a small team of passionate engineers committed to solving real-world business challenges. We recognized that while technology was advancing globally, many local businesses were struggling with outdated, inefficient systems.
                    </p>
                    <p>
                        "Anbessa" means Lion. It symbolizes strength, leadership, and pride. We bring these qualities to every project we touch. We don't just build software; we build the digital infrastructure that allows African businesses to roar on the global stage. From humble beginnings building custom websites, we have grown into a full-service consultancy trusted by major retail, pharmaceutical, and agricultural enterprises.
                    </p>
                </div>

                <div class="mission-vision-grid">
                    <div class="mv-card">
                        <div class="icon-box"><i class="fa-solid fa-compass"></i></div>
                        <h3>Our Mission</h3>
                        <p>To empower businesses with reliable, scalable, and innovative software solutions that drive efficiency and growth.</p>
                    </div>
                    <div class="mv-card">
                        <div class="icon-box"><i class="fa-solid fa-eye"></i></div>
                        <h3>Our Vision</h3>
                        <p>To be the premier technology partner for African enterprises, bridging the gap between traditional commerce and the digital future.</p>
                    </div>
                </div>

                <div class="values-section">
                    <h3 class="text-center">Core Values</h3>
                    <div class="values-grid">
                        <div class="value-item">
                            <i class="fa-solid fa-check-double"></i>
                            <h4>Integrity</h4>
                            <p>We deliver what we promise. Transparency is at the heart of our partnerships.</p>
                        </div>
                        <div class="value-item">
                            <i class="fa-solid fa-users"></i>
                            <h4>Client-Centricity</h4>
                            <p>Your success is our success. We tailor every solution to your specific needs.</p>
                        </div>
                        <div class="value-item">
                            <i class="fa-solid fa-lightbulb"></i>
                            <h4>Innovation</h4>
                            <p>We stay ahead of the curve, using the latest tech to give you a competitive edge.</p>
                        </div>
                        <div class="value-item">
                            <i class="fa-solid fa-shield-halved"></i>
                            <h4>Security</h4>
                            <p>We build with a security-first mindset, protecting your data and your reputation.</p>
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

.about-content {
    max-width: 900px;
    margin: 0 auto;
}

.story-section {
    margin-bottom: 60px;
}

.story-section p {
    color: var(--text-muted);
    font-size: 1.1rem;
    margin-bottom: 20px;
    line-height: 1.8;
}

.story-section h3 {
    font-size: 1.8rem;
    margin-bottom: 20px;
    color: var(--white);
    position: relative;
    display: inline-block;
}

.story-section h3::after {
    content: '';
    position: absolute;
    left: 0;
    bottom: -10px;
    width: 50px;
    height: 3px;
    background: var(--secondary-color);
}

.mission-vision-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    margin-bottom: 80px;
}

.mv-card {
    background: var(--card-bg);
    padding: 40px;
    border-radius: 20px;
    border: 1px solid var(--glass-border);
    transition: var(--transition);
}

.mv-card:hover {
    border-color: var(--primary-color);
    transform: translateY(-5px);
}

.icon-box {
    width: 60px;
    height: 60px;
    background: var(--glass-bg);
    color: var(--secondary-color);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    border-radius: 12px;
    margin-bottom: 20px;
}

.values-section h3 {
    margin-bottom: 40px;
    font-size: 2rem;
}

.values-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 30px;
}

.value-item {
    text-align: center;
    padding: 30px;
    background: rgba(255,255,255,0.02);
    border-radius: 15px;
    border: 1px solid var(--glass-border);
}

.value-item i {
    font-size: 2rem;
    color: var(--primary-color);
    margin-bottom: 15px;
}

.value-item h4 {
    margin-bottom: 10px;
    color: var(--white);
}

.value-item p {
    font-size: 0.9rem;
    color: var(--text-muted);
}

@media (max-width: 768px) {
    .mission-vision-grid {
        grid-template-columns: 1fr;
    }
}
</style>
