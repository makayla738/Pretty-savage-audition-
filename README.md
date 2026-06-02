# Pretty-savage-audition-
To audition in a girl group
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Pretty Savage Auditions</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial,sans-serif;
}

body{
    background:#111;
    color:white;
    line-height:1.6;
}

header{
    background:linear-gradient(135deg,#ff1493,#8000ff);
    text-align:center;
    padding:60px 20px;
}

header h1{
    font-size:3rem;
}

nav{
    background:#000;
    padding:15px;
    text-align:center;
    position:sticky;
    top:0;
}

nav a{
    color:white;
    text-decoration:none;
    margin:0 15px;
    font-weight:bold;
}

section{
    max-width:1000px;
    margin:auto;
    padding:50px 20px;
}

.card{
    background:#1e1e1e;
    padding:25px;
    border-radius:15px;
    margin-bottom:25px;
}

h2{
    color:#ff66cc;
    margin-bottom:15px;
}

input, textarea, select{
    width:100%;
    padding:12px;
    margin-top:8px;
    margin-bottom:15px;
    border:none;
    border-radius:8px;
}

button{
    background:#ff1493;
    color:white;
    border:none;
    padding:15px 25px;
    border-radius:8px;
    cursor:pointer;
    font-size:1rem;
}

button:hover{
    background:#ff4db8;
}

footer{
    text-align:center;
    padding:30px;
    background:#000;
}

ul{
    margin-left:20px;
}

.hero-btn{
    display:inline-block;
    margin-top:20px;
    background:white;
    color:#8000ff;
    padding:15px 25px;
    border-radius:8px;
    text-decoration:none;
    font-weight:bold;
}
</style>
</head>

<body>

<header>
    <h1>PRETTY SAVAGE AUDITIONS</h1>
    <p>Become the Next Pretty Savage Member!</p>
    <a href="#apply" class="hero-btn">Apply Now</a>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#requirements">Requirements</a>
    <a href="#rules">Rules</a>
    <a href="#apply">Apply</a>
</nav>

<section id="about">
    <div class="card">
        <h2>About Pretty Savage</h2>
        <p>
            Pretty Savage is a fierce, confident, stylish, and powerful girl group.
            We welcome talented girls from all backgrounds who are ready to shine.
        </p>
        <br>
        <p><strong>Motto:</strong> Be Bold. Be Fearless. Be Pretty Savage.</p>
    </div>
</section>

<section id="requirements">
    <div class="card">
        <h2>Requirements</h2>
        <ul>
            <li>Girls only</li>
            <li>Ages 10–15</li>
            <li>Any nationality welcome</li>
            <li>Must sing, dance, rap, or perform</li>
            <li>Recent headshot photo required</li>
            <li>Audition video required</li>
            <li>Parent/guardian permission required</li>
        </ul>
    </div>
</section>

<section id="rules">
    <div class="card">
        <h2>Rules & Requirements</h2>
        <ul>
            <li>Respect all applicants and staff.</li>
            <li>No bullying or harassment.</li>
            <li>All submissions must be your own work.</li>
            <li>Videos must be family-friendly.</li>
            <li>Applicants must have permission from a parent or guardian.</li>
        </ul>
    </div>
</section>

<section id="apply">
    <div class="card">
        <h2>Audition Application Form</h2>

        <form action="https://formsubmit.co/YOUR_EMAIL_HERE" method="POST">

            <label>Full Name</label>
            <input type="text" name="Full Name" required>

            <label>Stage Name</label>
            <input type="text" name="Stage Name">

            <label>Date of Birth</label>
            <input type="date" name="Date of Birth" required>

            <label>Country</label>
            <input type="text" name="Country" required>

            <label>Email</label>
            <input type="email" name="Email" required>

            <label>Talent Category</label>
            <select name="Talent">
                <option>Vocal</option>
                <option>Dance</option>
                <option>Rap</option>
                <option>Multiple Categories</option>
            </select>

            <label>Why do you want to join Pretty Savage?</label>
            <textarea rows="5" name="Reason"></textarea>

            <label>Link to Audition Video</label>
            <input type="url" name="Video Link">

            <label>Link to Headshot Photo</label>
            <input type="url" name="Headshot">

            <button type="submit">Submit Audition</button>

        </form>
    </div>
</section>

<footer>
    <p>© 2026 Pretty Savage Entertainment</p>
</footer>

</body>
</html>
