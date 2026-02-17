<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Purple Rotating Heart Runner</title>

<style>
body {
    margin: 0;
    padding: 0;
    background: #0f0f1a;
    overflow: hidden;
}

/* Center Container */
.container {
    position: relative;
    width: 100%;
    height: 100vh;
}

/* Heart Shape */
.heart {
    position: absolute;
    width: 100px;
    height: 100px;
    background: purple;
    transform: rotate(-45deg);
    animation: run 6s linear infinite, spin 2s linear infinite;
    box-shadow: 0 0 30px #a020f0, 0 0 60px #a020f0;
}

.heart:before,
.heart:after {
    content: "";
    position: absolute;
    width: 100px;
    height: 100px;
    background: purple;
    border-radius: 50%;
}

.heart:before {
    top: -50px;
    left: 0;
}

.heart:after {
    left: 50px;
    top: 0;
}

/* Running Animation */
@keyframes run {
    0% { left: -150px; top: 50%; }
    100% { left: 110%; top: 50%; }
}

/* Rotating Animation */
@keyframes spin {
    0% { transform: rotate(-45deg) rotate(0deg); }
    100% { transform: rotate(-45deg) rotate(360deg); }
}
</style>
</head>

<body>
<div class="container">
    <div class="heart"></div>
</div>
</body>
</html>
