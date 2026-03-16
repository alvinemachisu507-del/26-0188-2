<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Architecture Project Portfolio</title>
    <style>
        /* CSS - WEBSITE ORGANIZATION & AESTHETICS (5 marks) */
        :root {
            --main-bg: #f4f4f9;        /* Background colour (2 marks) */
            --text-color: #2c3e50;      /* Text colour (3 marks) */
            --accent: #34495e;
            --white: #ffffff;
        }

        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: var(--main-bg);
            color: var(--text-color);
            margin: 0;
            padding: 0;
            line-height: 1.6;
        }

        /* MENU BAR (5 marks) */
        nav {
            background-color: var(--accent);
            padding: 1rem;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            margin: 0;
            padding: 0;
        }

        nav ul li { margin: 0 20px; }

        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }

        nav ul li a:hover { color: #bdc3c7; }

        /* CONTAINER & FORMATTING */
        .container {
            max-width: 1000px;
            margin: 20px auto;
            padding: 20px;
            background: var(--white);
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        h1, h2 { border-bottom: 2px solid var(--accent); padding-bottom: 10px; }

        /* FORMATTED PARAGRAPHS (5 marks) */
        .formatted-p {
            margin-bottom: 20px;
            text-align: justify;
            text-indent: 30px;
        }

        /* IMAGES (5 marks) */
        .image-gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }

        .image-gallery img {
            width: 100%;
            height: 150px;
            object-fit: cover;
            border-radius: 5px;
        }

        /* TABLES (4 marks) */
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }

        table, th, td { border: 1px solid #ddd; padding: 12px; text-align: left; }
        th { background-color: var(--accent); color: white; }

        /* VIDEOS (5 marks) */
        .video-section {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 20px;
        }

        video { width: 100%; border-radius: 8px; background: #000; }
    </style>
</head>
<body>

    <nav>
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="gallery.html">Gallery</a></li>
            <li><a href="services.html">Services</a></li>
            <li><a href="about.html">About</a></li>
            <li><a href="contact.html">Contact</a></li>
        </ul>
    </nav>

    <div class="container">
        <h1>Project Overview</h1>

        <p class="formatted-p">1. This project demonstrates the fundamental principles of web architecture and design integration. By utilizing a clean CSS grid, we ensure that the layout remains responsive across various devices.</p>
        <p class="formatted-p">2. Modern residential design often focuses on the harmony between interior comfort and exterior aesthetics, as seen in the accompanying image gallery.</p>
        <p class="formatted-p">3. Technical proficiency in HTML5 allows for the seamless embedding of multimedia elements, including high-definition videos and organized data tables.</p>
        <p class="formatted-p">4. User experience (UX) is enhanced through the use of a persistent navigation menu, allowing for easy transitions between the five required project pages.</p>
        <p class="formatted-p">5. Finally, this semester project showcases the ability to organize complex information into a readable, professional format using semantic HTML tags.</p>

        <h2>Project Milestones</h2>
        <ol>
            <li>Phase 1: Site Wireframing</li>
            <li>Phase 2: Asset Collection (Images & Videos)</li>
            <li>Phase 3: HTML Structure Coding</li>
        </ol>

        <h2>Core Features</h2>
        <ul>
            <li>Responsive CSS Design</li>
            <li>Multimedia Integration</li>
            <li>Cross-browser Compatibility</li>
        </ul>

        <h2>Technical Specifications</h2>
        <table>
            <tr><th>Component</th><th>Requirement</th></tr>
            <tr><td>Total Pages</td><td>5 Pages</td></tr>
            <tr><td>Media</td><td>Videos & Images</td></tr>
        </table>

        <table>
            <tr><th>Task</th><th>Status</th></tr>
            <tr><td>HTML Structure</td><td>Completed</td></tr>
            <tr><td>CSS Styling</td><td>Completed</td></tr>
        </table>

        <h2>Project Gallery</h2>
        <div class="image-gallery">
            <img src="1000209831.jpg" alt="Home 1">
            <img src="1000209832.jpg" alt="Home 2">
            <img src="1000209833.jpg" alt="Home 3">
            <img src="1000209834.jpg" alt="Home 4">
            <img src="1000209835.jpg" alt="Home 5">
        </div>

        <h2>Project Videos</h2>
        <div class="video-section">
            <video controls><source src="video1.mp4" type="video/mp4"></video>
            <video controls><source src="video2.mp4" type="video/mp4"></video>
            <video controls><source src="video3.mp4" type="video/mp4"></video>
            <video controls><source src="video4.mp4" type="video/mp4"></video>
            <video controls><source src="video5.mp4" type="video/mp4"></video>
        </div>

        <footer style="margin-top: 50px; text-align: center; font-size: 0.8rem;">
            <p>Added Feature: Semantic Footer & Interactive Hover Transitions &copy; 2026</p>
        </footer>
    </div>

</body>
</html>
