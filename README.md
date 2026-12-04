
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AVENGERS: DOOMSDAY</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #080808;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}

/* NAVBAR */
nav {
    position: fixed;
    top: 0;
    width: 100%;
    padding: 22px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(0,0,0,0.85);
    z-index: 100;
    border-bottom: 1px solid #441010;
}

.logo {
    font-size: 20px;
    font-weight: bold;
    letter-spacing: 3px;
    color: #ed1d24;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    font-size: 13px;
    letter-spacing: 1px;
}

nav a:hover {
    color: red;
}

/* HERO SECTION */
.hero {
    min-height: 100vh;
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 120px 20px 60px;
    overflow: hidden;

    background:
    radial-gradient(ellipse at center, #661010 0%, #240505 40%, #050505 80%);
}

/* RED LIGHT EFFECT */
.hero::before {
    content: "";
    position: absolute;
    width: 600px;
    height: 600px;
    background: #e50914;
    filter: blur(180px);
    opacity: 0.2;
    animation: glow 4s infinite alternate;
}

@keyframes glow {
    from { opacity: 0.1; transform: scale(0.8); }
    to { opacity: 0.35; transform: scale(1.2); }
}

/* HERO CONTENT */
.hero-content {
    position: relative;
    z-index: 2;
    animation: enter 2s ease;
}

.marvel {
    display: inline-block;
    background: #ed1d24;
    padding: 7px 15px;
    font-weight: 900;
    font-size: 18px;
    margin-bottom: 25px;
    letter-spacing: 2px;
}

.hero h1 {
    font-size: clamp(45px, 10vw, 105px);
    font-weight: 900;
    line-height: 1;
    letter-spacing: 3px;
    text-shadow: 0 0 30px #e50914;
}

.hero h1 span {
    color: #ed1d24;
}

.tagline {
    margin-top: 25px;
    letter-spacing: 5px;
    color: #ccc;
    font-size: 13px;
}

.release {
    margin-top: 20px;
    color: #ff4545;
    letter-spacing: 3px;
    font-size: 15px;
}

/* BUTTONS */
.buttons {
    display: flex;
    gap: 15px;
    justify-content: center;
    flex-wrap: wrap;
    margin-top: 35px;
}

.btn {
    padding: 15px 28px;
    text-decoration: none;
    color: white;
    background: #ed1d24;
    border: 1px solid #ed1d24;
    font-weight: bold;
    letter-spacing: 2px;
    transition: 0.3s;
}

.btn:hover {
    background: transparent;
    box-shadow: 0 0 25px red;
}

.btn-outline {
    background: transparent;
}

/* COUNTDOWN */
.countdown-section {
    padding: 85px 20px;
    text-align: center;
    background: #0c0c0c;
}

.heading {
    color: #ed1d24;
    font-size: 35px;
    letter-spacing: 3px;
    margin-bottom: 15px;
}

.description {
    color: #999;
    margin-bottom: 35px;
}

.countdown {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.time-box {
    background: #171010;
    border: 1px solid #7c1717;
    padding: 25px 15px;
    width: 115px;
    box-shadow: 0 0 15px rgba(200,0,0,0.1);
}

.time-box h2 {
    font-size: 38px;
    color: #ed1d24;
}

.time-box p {
    color: #aaa;
    font-size: 12px;
    margin-top: 8px;
    letter-spacing: 2px;
}

/* TEASER */
.teaser {
    padding: 90px 8%;
    text-align: center;
    background: linear-gradient(#100505, #080808);
}

.video-container {
    max-width: 850px;
    margin: 35px auto 0;
    aspect-ratio: 16 / 9;
    border: 2px solid #791616;
    box-shadow: 0 0 30px rgba(255,0,0,0.2);
}

.video-container iframe {
    width: 100%;
    height: 100%;
    border: none;
}

/* STORY */
.story {
    padding: 80px 10%;
    text-align: center;
}

.story p {
    color: #aaa;
    line-height: 1.9;
    max-width: 750px;
    margin: 20px auto;
    font-size: 16px;
}

/* FINAL MESSAGE */
.final {
    min-height: 350px;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    text-align: center;
    background: radial-gradient(#5c0808, #080808 70%);
    padding: 50px 20px;
}

.final h2 {
    font-size: clamp(35px, 7vw, 65px);
    color: #ed1d24;
    text-shadow: 0 0 25px red;
}

.final p {
    margin-top: 20px;
    letter-spacing: 4px;
    color: #aaa;
}

/* PARTICLES */
.particle {
    position: fixed;
    bottom: -20px;
    width: 4px;
    height: 4px;
    border-radius: 50%;
    background: #ff3b24;
    box-shadow: 0 0 10px red;
    pointer-events: none;
    z-index: 5;
    animation: rise linear infinite;
}

@keyframes rise {
    from {
        transform: translateY(0);
        opacity: 0;
    }
    20% { opacity: 1; }
    to {
        transform: translateY(-110vh);
        opacity: 0;
    }
}

/* INTRO ANIMATION */
@keyframes enter {
    from {
        opacity: 0;
        transform: translateY(50px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* FOOTER */
footer {
    padding: 25px;
    text-align: center;
    color: #666;
    background: #050505;
    font-size: 12px;
    letter-spacing: 2px;
}

/* MOBILE */
@media(max-width:600px) {
    nav {
        padding: 18px 5%;
    }

    nav a {
        margin-left: 10px;
        font-size: 10px;
    }

    .logo {
        font-size: 15px;
    }

    .time-box {
        width: 75px;
        padding: 18px 5px;
    }

    .time-box h2 {
        font-size: 27px;
    }

    .heading {
        font-size: 26px;
    }
}
</style>
</head>

<body>

<!-- NAVIGATION -->
<nav>
    <div class="logo">MARVEL</div>

    <div>
        <a href="#home">HOME</a>
        <a href="#countdown">COUNTDOWN</a>
        <a href="#teaser">TEASER</a>
    </div>
</nav>

<!-- HERO -->
<section class="hero" id="home">

    <div class="hero-content">

        <div class="marvel">MARVEL STUDIOS</div>

        <h1>
            AVENGERS<br>
            <span>DOOMSDAY</span>
        </h1>

        <p class="tagline">
            THE END OF EVERYTHING BEGINS.
        </p>

        <p class="release">
            IN INDIAN THEATRES · DECEMBER 17, 2026
        </p>

        <div class="buttons">
            <a href="#countdown" class="btn">
                COUNTDOWN
            </a>

            <a href="#teaser" class="btn btn-outline">
                WATCH TEASER
            </a>
        </div>

    </div>

</section>

<!-- COUNTDOWN -->
<section class="countdown-section" id="countdown">

    <h2 class="heading">THE FINAL COUNTDOWN</h2>

    <p class="description">
        Time is running out. The Avengers must unite.
    </p>

    <div class="countdown">

        <div class="time-box">
            <h2 id="days">00</h2>
            <p>DAYS</p>
        </div>

        <div class="time-box">
            <h2 id="hours">00</h2>
            <p>HOURS</p>
        </div>

        <div class="time-box">
            <h2 id="minutes">00</h2>
            <p>MINUTES</p>
        </div>

        <div class="time-box">
            <h2 id="seconds">00</h2>
            <p>SECONDS</p>
        </div>

    </div>

</section>

<!-- TEASER -->
<section class="teaser" id="teaser">

    <h2 class="heading">THE OFFICIAL TRAILER</h2>

    <p class="description">
        Witness the beginning of the end.
    </p>

    <div class="video-container">

        <iframe
            src="https://www.youtube.com/embed/fxNh27fRdYA"
            title="Avengers Doomsday Official Trailer"
            allowfullscreen>
        </iframe>

    </div>

</section>

<!-- STORY -->
<section class="story">

    <h2 class="heading">A NEW THREAT RISES</h2>

    <p>
        The Marvel universe faces an unprecedented threat.
        Heroes from three distinct universes are set on a
        collision course against a powerful enemy.

        The Avengers must stand together.
        But will they be able to stop Doctor Doom?
    </p>

</section>

<!-- FINAL -->
<section class="final">

    <h2>DOOMSDAY IS COMING.</h2>

    <p>ONE UNIVERSE. ONE LAST STAND.</p>

</section>

<footer>
    FAN-MADE WEBSITE | NOT AN OFFICIAL MARVEL WEBSITE
    <br><br>
    AVENGERS: DOOMSDAY
</footer>

<script>

// MOVIE RELEASE DATE - INDIA
const releaseDate = new Date(
    "2026-12-17T00:00:00+05:30"
).getTime();

// COUNTDOWN FUNCTION
function updateCountdown() {

    const now = new Date().getTime();

    const distance = releaseDate - now;

    if (distance <= 0) {

        document.getElementById("days").innerText = "00";
        document.getElementById("hours").innerText = "00";
        document.getElementById("minutes").innerText = "00";
        document.getElementById("seconds").innerText = "00";

        return;
    }

    const days = Math.floor(
        distance / (1000 * 60 * 60 * 24)
    );

    const hours = Math.floor(
        (distance / (1000 * 60 * 60)) % 24
    );

    const minutes = Math.floor(
        (distance / (1000 * 60)) % 60
    );

    const seconds = Math.floor(
        (distance / 1000) % 60
    );

    document.getElementById("days").innerText =
        String(days).padStart(2, "0");

    document.getElementById("hours").innerText =
        String(hours).padStart(2, "0");

    document.getElementById("minutes").innerText =
        String(minutes).padStart(2, "0");

    document.getElementById("seconds").innerText =
        String(seconds).padStart(2, "0");
}

// UPDATE EVERY SECOND
updateCountdown();
setInterval(updateCountdown, 1000);


// FLOATING RED PARTICLES
function createParticle() {

    const particle = document.createElement("div");

    particle.classList.add("particle");

    particle.style.left = Math.random() * 100 + "vw";

    particle.style.animationDuration =
        (Math.random() * 5 + 4) + "s";

    particle.style.opacity = Math.random();

    document.body.appendChild(particle);

    setTimeout(() => {
        particle.remove();
    }, 9000);
}

setInterval(createParticle, 250);

</script>

</body>
</html>
