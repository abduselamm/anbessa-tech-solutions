<template>
    <div class="page-container section-padding">
        <div class="container">
            <div class="section-header text-center">
                <h2>Contact <span class="highlight">Us</span></h2>
                <p>Let's build something great together.</p>
            </div>

            <div class="contact-grid">
                <!-- Info Column -->
                <div class="contact-info">
                    <h3>Get in Touch</h3>
                    <p>Have a project in mind or want to consult with our experts? Reach out to us directly.</p>
                    
                    <div class="info-item">
                        <div class="icon"><i class="fa-solid fa-phone"></i></div>
                        <div>
                            <h4>Phone</h4>
                            <p>+251 900 00 00 00</p>
                        </div>
                    </div>
                    
                    <div class="info-item">
                        <div class="icon"><i class="fa-solid fa-envelope"></i></div>
                        <div>
                            <h4>Email</h4>
                            <p>info@anbessatech.com</p>
                        </div>
                    </div>

                    <div class="info-item">
                        <div class="icon"><i class="fa-solid fa-location-dot"></i></div>
                        <div>
                            <h4>Office</h4>
                            <p>Addis Ababa, Ethiopia</p>
                        </div>
                    </div>

                    <div class="social-connect">
                        <h4>Follow Us</h4>
                        <div class="social-icons">
                            <a href="#"><i class="fa-brands fa-linkedin"></i></a>
                            <a href="#"><i class="fa-brands fa-twitter"></i></a>
                            <a href="#"><i class="fa-brands fa-telegram"></i></a>
                        </div>
                    </div>
                </div>

                <!-- Form Column -->
                <div class="contact-form-wrapper">
                    <form @submit.prevent class="contact-form">
                        <div class="form-group">
                            <label>Name</label>
                            <input type="text" placeholder="Your Name" />
                        </div>
                        <div class="form-group">
                            <label>Email</label>
                            <input type="email" placeholder="Your Email" />
                        </div>
                        <div class="form-group">
                            <label>Service Interest</label>
                            <select>
                                <option>General Inquiry</option>
                                <option>ERP Solution</option>
                                <option>Custom Software</option>
                                <option>Mobile App</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label>Message</label>
                            <textarea rows="5" placeholder="Tell us about your project..."></textarea>
                        </div>
                        <button type="submit" class="btn-primary">Send Message</button>
                    </form>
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

.contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.5fr;
    gap: 60px;
}

.contact-info h3 {
    margin-bottom: 20px;
    font-size: 1.8rem;
}

.contact-info p {
    color: var(--text-muted);
    margin-bottom: 40px;
}

.info-item {
    display: flex;
    gap: 20px;
    margin-bottom: 30px;
}

.info-item .icon {
    width: 50px;
    height: 50px;
    background: var(--glass-bg);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--secondary-color);
    font-size: 1.2rem;
}

.info-item h4 {
    margin-bottom: 5px;
    color: var(--white);
}

.social-icons {
    display: flex;
    gap: 15px;
    margin-top: 15px;
}

.social-icons a {
    width: 40px;
    height: 40px;
    background: var(--card-bg);
    border: 1px solid var(--glass-border);
    border-radius: 8px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--text-light);
}

.social-icons a:hover {
    background: var(--primary-color);
    color: var(--white);
}

/* Form */
.contact-form-wrapper {
    background: var(--card-bg);
    padding: 40px;
    border-radius: 20px;
    border: 1px solid var(--glass-border);
}

.form-group {
    margin-bottom: 25px;
}

.form-group label {
    display: block;
    margin-bottom: 10px;
    color: var(--text-light);
    font-weight: 500;
}

.form-group input, .form-group textarea, .form-group select {
    width: 100%;
    padding: 12px 15px;
    background: rgba(0,0,0,0.3);
    border: 1px solid var(--glass-border);
    border-radius: 8px;
    color: var(--white);
    font-family: inherit;
    transition: var(--transition);
}

.form-group input:focus, .form-group textarea:focus, .form-group select:focus {
    outline: none;
    border-color: var(--primary-color);
    background: rgba(0,0,0,0.5);
}

@media (max-width: 768px) {
    .contact-grid {
        grid-template-columns: 1fr;
    }
}
</style>
