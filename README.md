# Task-1-web

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Webpage</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Welcome to My Website</h1>
        <p>Learning Basics of Web Development</p>
    </header>

    <section>
        <h2>About Web Development</h2>
        <p>
            Web development is the process of creating websites
            using HTML, CSS and JavaScript.
        </p>

        <img src="https://placehold.co/600x300/0284c7/ffffff?text=Web+Development"
             alt="Web Development Image">

        <h2>Technologies Used</h2>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>

        <a href="https://www.w3schools.com/" target="_blank">
            Learn Web Development
        </a>

        <br><br>

        <button onclick="showMessage()">Click Me</button>
    </section>

    <footer>
        <p>Created for Web Development Task 1</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>

body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background-color: #f0f8ff;
    color: #333;
}

header {
    background-color: #075985;
    color: white;
    text-align: center;
    padding: 30px;
}

section {
    background-color: white;
    margin: 30px auto;
    padding: 25px;
    max-width: 800px;
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

h2 {
    color: #075985;
}

img {
    width: 100%;
    max-width: 600px;
    height: auto;
    display: block;
    margin: 20px auto;
    border-radius: 10px;
}

a {
    color: #0284c7;
    text-decoration: none;
    font-weight: bold;
}

button {
    background-color: #0284c7;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-size: 16px;
}

button:hover {
    background-color: #075985;
}

footer {
    background-color: #075985;
    color: white;
    text-align: center;
    padding: 15px;
}

function showMessage() {
    alert("Hello! Welcome to My First Webpage.");
}
