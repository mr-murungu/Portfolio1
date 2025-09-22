<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <link rel="stylesheet" href="styles.css">
    <script>
        // Function to validate the contact form
        function validateForm(event) {
            const name = document.getElementById('name').value;
            const email = document.getElementById('email').value;
            const message = document.getElementById('message').value;

            if (name === '' || email === '' || message === '') {
                alert('All fields are required!');
                event.preventDefault(); // Prevent form submission
            } else {
                alert('Message sent!'); // Confirmation message
            }
        }

        // Function to toggle the display of skills
        function toggleSkills() {
            const skillsSection = document.getElementById('skills');
            if (skillsSection.style.display === 'none' || skillsSection.style.display === '') {
                skillsSection.style.display = 'block';
            } else {
                skillsSection.style.display = 'none';
            }
        }

        // Add event listener for form submission
        window.onload = function() {
            const form = document.querySelector('form');
            form.addEventListener('submit', validateForm);
        }
    </script>
</head>
<body>
    <header>
        <h1>My Portfolio</h1>
        <nav>
            <ul>
                <li><a href="#about">About</a></li>
                <li><a href="#portfolio">Portfolio</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>

    <section id="about">
        <h2>About Me</h2>
        <p>Hello! I'm Mr Murungu, a <em>developing</em> Software Engineer who is passionate about creating innovative and efficient software that meets the needs of stakeholders.
        As a budding software engineer, I'm constantly learning and improving my craft.
        In my journey of pursuing the degree, my main objectives are to gain experience and skills in designing, developing, and delivering high-quality software solutions.</p>
    </section>

    <section id="portfolio">
        <h2>My Skills</h2>
        <button onclick="toggleSkills()">Toggle Skills</button>
        <div id="skills" style="display: none;">
            <div class="Coding">
                <h3>Programming Languages</h3>
                <p>I'm versatile in Python and Java.</p>
            </div>
            <div class="Databases">
                <h3>Database Systems</h3>
                <p>I'm very confident in dealing with MySQL.</p>
            </div>
            <div class="Operating Systems">
                <h3>Familiar OS'</h3>
                <p>For the meantime, I've managed to familiarize myself with Windows and MacOS.</p>
            </div>
        </div>
    </section>

    <section id="contact">
        <h2>Contact Me</h2>
        <form>
            <label for="name">Name:</label>
            <input type="text" id="name" name="name" required>
            
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
            
            <label for="message">Message:</label>
            <textarea id="message" name="message" required></textarea>
            
            <button type="submit">Send</button>
        </form>
    </section>

    <footer>
        <h2>Connect with Me</h2>
        <ul class="social-media">
            <li><a href="https://instagram.com" target="_blank">Instagram</a></li>
            <li><a href="https://github.com" target="_blank">GitHub</a></li>
            <li><a href="https://twitter.com" target="_blank">Twitter</a></li>
        </ul>
        <a href="#contact">Go to Contact Section</a>
    </footer>
</body>
</html>
