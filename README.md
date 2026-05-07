# school
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Modern School - Excellence in Education</title>

    <!-- ==================== INTERNAL CSS ==================== -->
    <style>
        /* ===== RESET AND BASE STYLES ===== */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        /* Define reusable colors as CSS variables */
        :root {
            --primary-blue: #1e40af;
            --light-blue: #3b82f6;
            --dark-blue: #1e3a8a;
            --white: #ffffff;
            --light-gray: #f3f4f6;
            --dark-gray: #4b5563;
            --text-dark: #1f2937;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: var(--text-dark);
            background-color: var(--white);
        }

        /* ===== HEADER AND NAVIGATION ===== */
        header {
            background: linear-gradient(135deg, var(--primary-blue) 0%, var(--light-blue) 100%);
            color: var(--white);
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }

        .header-container {
            max-width: 1200px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .school-name {
            font-size: 1.8rem;
            font-weight: bold;
            letter-spacing: 1px;
        }

        /* Navigation menu */
        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a {
            color: var(--white);
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            position: relative;
        }

        /* Hover effect on navigation links */
        nav a:hover {
            color: var(--light-gray);
            transform: translateY(-2px);
        }

        /* Underline animation on hover */
        nav a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            bottom: -5px;
            left: 0;
            background-color: var(--light-gray);
            transition: width 0.3s ease;
        }

        nav a:hover::after {
            width: 100%;
        }

        /* Mobile menu toggle button (hidden by default) */
        .menu-toggle {
            display: none;
            background: none;
            border: none;
            color: var(--white);
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* ===== RESPONSIVE MOBILE MENU ===== */
        @media (max-width: 768px) {
            nav ul {
                display: none;
                position: absolute;
                top: 60px;
                left: 0;
                right: 0;
                flex-direction: column;
                background: var(--primary-blue);
                padding: 1rem;
                gap: 0;
            }

            nav ul.active {
                display: flex;
            }

            nav li {
                padding: 0.5rem 0;
                border-bottom: 1px solid rgba(255, 255, 255, 0.1);
            }

            .menu-toggle {
                display: block;
            }

            .school-name {
                font-size: 1.3rem;
            }
        }

        /* ===== MAIN CONTAINER ===== */
        main {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }

        section {
            padding: 3rem 0;
            scroll-margin-top: 80px;
        }

        /* ===== HOME SECTION ===== */
        #home {
            background: linear-gradient(135deg, var(--light-blue) 0%, var(--primary-blue) 100%);
            color: var(--white);
            text-align: center;
            padding: 5rem 2rem;
            border-radius: 10px;
            margin-top: 2rem;
        }

        .home-content h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            animation: slideInDown 0.8s ease-out;
        }

        .home-content p {
            font-size: 1.1rem;
            margin-bottom: 2rem;
            animation: slideInUp 0.8s ease-out;
        }

        /* Animations */
        @keyframes slideInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* ===== BUTTONS ===== */
        button {
            background-color: var(--primary-blue);
            color: var(--white);
            border: none;
            padding: 0.8rem 2rem;
            font-size: 1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: 600;
        }

        button:hover {
            background-color: var(--dark-blue);
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(30, 64, 175, 0.3);
        }

        button:active {
            transform: translateY(-1px);
        }

        /* ===== SECTION HEADINGS ===== */
        h2 {
            font-size: 2rem;
            color: var(--primary-blue);
            margin-bottom: 2rem;
            text-align: center;
            position: relative;
            padding-bottom: 1rem;
        }

        /* Underline for section headings */
        h2::after {
            content: '';
            position: absolute;
            width: 100px;
            height: 3px;
            background-color: var(--light-blue);
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
        }

        /* ===== ABOUT SECTION ===== */
        #about {
            background-color: var(--light-gray);
            border-radius: 10px;
            padding: 3rem;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 2rem;
            align-items: center;
        }

        .about-text h3 {
            color: var(--primary-blue);
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .about-text p {
            margin-bottom: 1rem;
            line-height: 1.8;
            color: var(--dark-gray);
        }

        .about-features {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 1rem;
            margin-top: 1.5rem;
        }

        .feature {
            background: var(--white);
            padding: 1rem;
            border-radius: 5px;
            box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
        }

        .feature:hover {
            box-shadow: 0 5px 15px rgba(30, 64, 175, 0.2);
            transform: translateY(-5px);
        }

        .feature-icon {
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        .feature h4 {
            color: var(--primary-blue);
            margin-bottom: 0.5rem;
        }

        @media (max-width: 768px) {
            .about-content {
                grid-template-columns: 1fr;
            }

            .about-features {
                grid-template-columns: 1fr;
            }
        }

        /* ===== COURSES SECTION ===== */
        #courses {
            background-color: var(--white);
        }

        .courses-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
        }

        .course-card {
            background: var(--light-gray);
            border-radius: 8px;
            padding: 2rem;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
            transition: all 0.3s ease;
            border-top: 4px solid var(--light-blue);
        }

        /* Hover effect on course cards */
        .course-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 10px 20px rgba(30, 64, 175, 0.2);
            background: var(--white);
        }

        .course-card h3 {
            color: var(--primary-blue);
            margin-bottom: 1rem;
            font-size: 1.3rem;
        }

        .course-card p {
            color: var(--dark-gray);
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }

        .course-card .btn-enroll {
            background-color: var(--light-blue);
            padding: 0.6rem 1.5rem;
            font-size: 0.9rem;
        }

        .course-card .btn-enroll:hover {
            background-color: var(--primary-blue);
        }

        @media (max-width: 768px) {
            .courses-container {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 480px) {
            .courses-container {
                grid-template-columns: 1fr;
            }
        }

        /* ===== CONTACT SECTION ===== */
        #contact {
            background: linear-gradient(135deg, var(--light-gray) 0%, var(--white) 100%);
            border-radius: 10px;
            padding: 3rem;
        }

        .contact-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info h3,
        .contact-form h3 {
            color: var(--primary-blue);
            margin-bottom: 1.5rem;
            font-size: 1.3rem;
        }

        .contact-info p {
            margin-bottom: 1rem;
            color: var(--dark-gray);
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .contact-info-icon {
            font-size: 1.3rem;
            color: var(--light-blue);
        }

        /* ===== CONTACT FORM ===== */
        .contact-form {
            background: var(--white);
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        label {
            display: block;
            margin-bottom: 0.5rem;
            color: var(--text-dark);
            font-weight: 600;
        }

        input,
        textarea {
            width: 100%;
            padding: 0.8rem;
            border: 2px solid var(--light-gray);
            border-radius: 5px;
            font-family: inherit;
            font-size: 1rem;
            transition: border-color 0.3s ease;
        }

        input:focus,
        textarea:focus {
            outline: none;
            border-color: var(--light-blue);
            box-shadow: 0 0 5px rgba(59, 130, 246, 0.3);
        }

        textarea {
            resize: vertical;
            min-height: 120px;
        }

        /* Form error styling */
        .form-group.error input,
        .form-group.error textarea {
            border-color: #ef4444;
            background-color: rgba(239, 68, 68, 0.05);
        }

        .error-message {
            color: #ef4444;
            font-size: 0.85rem;
            margin-top: 0.3rem;
            display: none;
        }

        .form-group.error .error-message {
            display: block;
        }

        /* Success message */
        .success-message {
            background-color: #10b981;
            color: var(--white);
            padding: 1rem;
            border-radius: 5px;
            margin-bottom: 1rem;
            display: none;
            animation: slideInDown 0.5s ease-out;
        }

        .success-message.show {
            display: block;
        }

        @media (max-width: 768px) {
            .contact-container {
                grid-template-columns: 1fr;
            }

            #contact {
                padding: 2rem;
            }
        }

        /* ===== SUBMIT BUTTON ===== */
        .btn-submit {
            width: 100%;
            padding: 1rem;
            font-size: 1rem;
        }

        /* ===== WELCOME BUTTON ===== */
        .btn-welcome {
            margin-bottom: 2rem;
            padding: 1rem 2rem;
            font-size: 1rem;
        }

        /* ===== FOOTER ===== */
        footer {
            background-color: var(--primary-blue);
            color: var(--white);
            text-align: center;
            padding: 2rem;
            margin-top: 3rem;
        }

        footer p {
            margin: 0;
        }

        /* ===== RESPONSIVE ADJUSTMENTS ===== */
        @media (max-width: 768px) {
            main {
                padding: 0 1rem;
            }

            section {
                padding: 2rem 0;
            }

            h1 {
                font-size: 2rem;
            }

            h2 {
                font-size: 1.5rem;
            }

            .home-content h1 {
                font-size: 1.8rem;
            }

            .about-text h3,
            .contact-form h3,
            .contact-info h3 {
                font-size: 1.1rem;
            }
        }

        @media (max-width: 480px) {
            header {
                padding: 1rem;
            }

            .school-name {
                font-size: 1.3rem;
            }

            .home-content h1 {
                font-size: 1.5rem;
            }

            .home-content p {
                font-size: 0.95rem;
            }

            button {
                padding: 0.6rem 1.5rem;
                font-size: 0.9rem;
            }
        }

        /* Accessibility - focus visible */
        a:focus-visible,
        button:focus-visible,
        input:focus-visible,
        textarea:focus-visible {
            outline: 2px solid var(--light-blue);
            outline-offset: 2px;
        }
    </style>
</head>
<body>
    <!-- ==================== HEADER ==================== -->
    <header>
        <div class="header-container">
            <div class="school-name">🎓 Modern School</div>
            
            <!-- Navigation Menu -->
            <nav>
                <button class="menu-toggle" id="menuToggle">☰</button>
                <ul id="navMenu">
                    <li><a href="#home">Home</a></li>
                    <li><a href="#about">About</a></li>
                    <li><a href="#courses">Courses</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- ==================== MAIN CONTENT ==================== -->
    <main>
        <!-- ===== HOME SECTION ===== -->
        <section id="home">
            <div class="home-content">
                <h1>Welcome to Modern School</h1>
                <p>Excellence in Education, Building Future Leaders</p>
                
                <!-- Interactive Welcome Button -->
                <button class="btn-welcome" id="welcomeBtn">Click for Welcome Message</button>
                <div id="welcomeMessage"></div>
            </div>
        </section>

        <!-- ===== ABOUT SECTION ===== -->
        <section id="about">
            <h2>About Our School</h2>
            
            <div class="about-content">
                <div class="about-text">
                    <h3>Our Mission</h3>
                    <p>
                        Modern School is dedicated to providing quality education that empowers students 
                        to achieve their dreams and become responsible citizens. With state-of-the-art 
                        facilities and experienced teachers, we create an environment where learning thrives.
                    </p>
                    <p>
                        Our commitment is to nurture talent, encourage creativity, and develop critical 
                        thinking skills that prepare students for the challenges of tomorrow.
                    </p>
                </div>

                <!-- Features Grid -->
                <div class="about-features">
                    <div class="feature">
                        <div class="feature-icon">📚</div>
                        <h4>Expert Teachers</h4>
                        <p>Qualified and experienced educators dedicated to your success</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">🔬</div>
                        <h4>Modern Labs</h4>
                        <p>State-of-the-art science and computer laboratories</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">⚽</div>
                        <h4>Sports</h4>
                        <p>Comprehensive sports programs for physical development</p>
                    </div>
                    <div class="feature">
                        <div class="feature-icon">🏆</div>
                        <h4>Achievements</h4>
                        <p>Consistent excellence in academics and extracurriculars</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===== COURSES SECTION ===== -->
        <section id="courses">
            <h2>Our Courses</h2>
            
            <div class="courses-container">
                <!-- Course 1 -->
                <div class="course-card">
                    <h3>📖 Mathematics</h3>
                    <p>
                        Master fundamental to advanced mathematical concepts including algebra, 
                        geometry, calculus, and statistics.
                    </p>
                    <button class="btn-enroll">Enroll Now</button>
                </div>

                <!-- Course 2 -->
                <div class="course-card">
                    <h3>🧬 Science</h3>
                    <p>
                        Explore Physics, Chemistry, and Biology through hands-on experiments 
                        and interactive learning sessions.
                    </p>
                    <button class="btn-enroll">Enroll Now</button>
                </div>

                <!-- Course 3 -->
                <div class="course-card">
                    <h3>🌍 English</h3>
                    <p>
                        Develop communication skills, literature appreciation, and writing abilities 
                        through comprehensive language training.
                    </p>
                    <button class="btn-enroll">Enroll Now</button>
                </div>

                <!-- Course 4 -->
                <div class="course-card">
                    <h3>💻 Computer Science</h3>
                    <p>
                        Learn programming, web development, and IT fundamentals with practical 
                        projects and real-world applications.
                    </p>
                    <button class="btn-enroll">Enroll Now</button>
                </div>

                <!-- Course 5 -->
                <div class="course-card">
                    <h3>🎨 Arts & Humanities</h3>
                    <p>
                        Explore history, geography, philosophy, and social sciences to understand 
                        the world and society better.
                    </p>
                    <button class="btn-enroll">Enroll Now</button>
                </div>

                <!-- Course 6 -->
                <div class="course-card">
                    <h3>🎵 Music & Sports</h3>
                    <p>
                        Develop artistic talent and physical fitness through music lessons and 
                        sports training programs.
                    </p>
                    <button class="btn-enroll">Enroll Now</button>
                </div>
            </div>
        </section>

        <!-- ===== CONTACT SECTION ===== -->
        <section id="contact">
            <h2>Get in Touch</h2>
            
            <div class="contact-container">
                <!-- Contact Information -->
                <div class="contact-info">
                    <h3>Contact Information</h3>
                    <p>
                        <span class="contact-info-icon">📍</span>
                        123 Education Street, Learning City, LC 45678
                    </p>
                    <p>
                        <span class="contact-info-icon">📞</span>
                        +1 (555) 123-4567
                    </p>
                    <p>
                        <span class="contact-info-icon">✉️</span>
                        info@modernschool.edu
                    </p>
                    <p>
                        <span class="contact-info-icon">⏰</span>
                        Monday - Friday: 8:00 AM - 4:00 PM
                    </p>
                </div>

                <!-- Contact Form -->
                <div class="contact-form">
                    <h3>Send us a Message</h3>
                    
                    <!-- Success Message -->
                    <div class="success-message" id="successMessage">
                        ✓ Thank you! Your message has been sent successfully.
                    </div>

                    <!-- Contact Form -->
                    <form id="contactForm">
                        <!-- Name Field -->
                        <div class="form-group">
                            <label for="name">Full Name *</label>
                            <input type="text" id="name" placeholder="Enter your full name">
                            <div class="error-message">Please enter your name</div>
                        </div>

                        <!-- Email Field -->
                        <div class="form-group">
                            <label for="email">Email Address *</label>
                            <input type="email" id="email" placeholder="Enter your email">
                            <div class="error-message">Please enter a valid email</div>
                        </div>

                        <!-- Message Field -->
                        <div class="form-group">
                            <label for="message">Message *</label>
                            <textarea id="message" placeholder="Type your message here..."></textarea>
                            <div class="error-message">Please enter your message</div>
                        </div>

                        <!-- Submit Button -->
                        <button type="submit" class="btn-submit">Send Message</button>
                    </form>
                </div>
            </div>
        </section>
    </main>

    <!-- ==================== FOOTER ==================== -->
    <footer>
        <p>&copy; 2024 Modern School. All rights reserved. | Excellence in Education</p>
    </footer>

    <!-- ==================== INTERNAL JAVASCRIPT ==================== -->
    <script>
        // ===== MOBILE MENU TOGGLE =====
        const menuToggle = document.getElementById('menuToggle');
        const navMenu = document.getElementById('navMenu');

        // Toggle mobile menu on button click
        menuToggle.addEventListener('click', function() {
            navMenu.classList.toggle('active');
        });

        // Close mobile menu when a link is clicked
        const navLinks = navMenu.querySelectorAll('a');
        navLinks.forEach(link => {
            link.addEventListener('click', function() {
                navMenu.classList.remove('active');
            });
        });

        // ===== WELCOME MESSAGE BUTTON =====
        const welcomeBtn = document.getElementById('welcomeBtn');
        const welcomeMessage = document.getElementById('welcomeMessage');
        let messageVisible = false;

        welcomeBtn.addEventListener('click', function() {
            if (messageVisible) {
                // Hide the message
                welcomeMessage.innerHTML = '';
                welcomeMessage.style.display = 'none';
                welcomeBtn.textContent = 'Click for Welcome Message';
                messageVisible = false;
            } else {
                // Show the message
                welcomeMessage.innerHTML = '<p style="font-size: 1.2rem; margin-top: 1.5rem;">🎉 Welcome to Modern School! We\'re excited to have you here!</p>';
                welcomeMessage.style.display = 'block';
                welcomeBtn.textContent = 'Hide Message';
                messageVisible = true;
            }
        });

        // ===== CONTACT FORM VALIDATION =====
        const contactForm = document.getElementById('contactForm');
        const nameInput = document.getElementById('name');
        const emailInput = document.getElementById('email');
        const messageInput = document.getElementById('message');
        const successMessage = document.getElementById('successMessage');

        // Form submission
        contactForm.addEventListener('submit', function(e) {
            e.preventDefault();

            // Reset error states
            clearErrors();

            // Validate form fields
            let isValid = true;

            // Validate name (not empty)
            if (nameInput.value.trim() === '') {
                showError(nameInput);
                isValid = false;
            }

            // Validate email (not empty and valid format)
            if (!validateEmail(emailInput.value.trim())) {
                showError(emailInput);
                isValid = false;
            }

            // Validate message (not empty)
            if (messageInput.value.trim() === '') {
                showError(messageInput);
                isValid = false;
            }

            // If form is valid, show success message and reset form
            if (isValid) {
                // Show success message
                successMessage.classList.add('show');

                // Display alert
                alert('Thank you for contacting us! We will get back to you soon.');

                // Reset form
                contactForm.reset();

                // Hide success message after 5 seconds
                setTimeout(function() {
                    successMessage.classList.remove('show');
                }, 5000);
            }
        });

        // ===== VALIDATION HELPER FUNCTIONS =====

        /**
         * Validate email format
         * Checks if email has proper structure
         */
        function validateEmail(email) {
            // Regular expression for email validation
            const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
            return email !== '' && emailRegex.test(email);
        }

        /**
         * Show error state on a field
         */
        function showError(inputElement) {
            const formGroup = inputElement.closest('.form-group');
            formGroup.classList.add('error');
        }

        /**
         * Clear all error states
         */
        function clearErrors() {
            const formGroups = document.querySelectorAll('.form-group');
            formGroups.forEach(group => {
                group.classList.remove('error');
            });
        }

        // ===== COURSE ENROLLMENT =====
        /**
         * Handle course enrollment button clicks
         * Demonstrates simple interactivity
         */
        const enrollButtons = document.querySelectorAll('.btn-enroll');
        enrollButtons.forEach(button => {
            button.addEventListener('click', function(e) {
                e.preventDefault();
                alert('Thank you for your interest! Please fill the contact form to proceed with enrollment.');
            });
        });

        // ===== SMOOTH SCROLLING FOR NAVIGATION LINKS =====
        /**
         * Smooth scroll behavior for internal links
         */
        const links = document.querySelectorAll('nav a');
        links.forEach(link => {
            link.addEventListener('click', function(e) {
                const href = this.getAttribute('href');
                if (href.startsWith('#')) {
                    e.preventDefault();
                    const targetSection = document.querySelector(href);
                    if (targetSection) {
                        targetSection.scrollIntoView({
                            behavior: 'smooth',
                            block: 'start'
                        });
                    }
                }
            });
        });
    </script>
</body>
</html>
