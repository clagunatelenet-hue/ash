# ash
sample
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Personal Vlog & Portfolio</title>

<style>
:root {
    --pink: #ff1493;
    --purple: #a020f0;
    --light: #fff;
    --dark: #24202a;
    --soft: #fdf4fc;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: Arial, sans-serif;
    background: var(--soft);
    color: var(--dark);
}

header {
    background: white;
    box-shadow: 0 2px 15px #d9b5e5;
}

.cover {
    height: 280px;
    position: relative;
    overflow: hidden;
    background: linear-gradient(120deg, #ffb6e6, #a020f0);
}

.cover img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
    display: none;
}

.cover-title {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    color: white;
    font-size: 36px;
    font-weight: bold;
    text-shadow: 2px 2px 10px #5b176d;
    padding: 20px;
}

.profile-area {
    text-align: center;
    padding: 20px;
}

.profile-pic {
    width: 115px;
    height: 115px;
    border-radius: 50%;
    border: 5px solid white;
    object-fit: cover;
    margin-top: -75px;
    position: relative;
    background: #f5c5ed;
}

.profile-area h1 {
    color: var(--purple);
    margin-top: 10px;
}

.profile-area p {
    color: #777;
    margin-top: 7px;
}

nav {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 12px;
    padding: 15px;
}

nav a {
    color: var(--purple);
    text-decoration: none;
    font-weight: bold;
}

nav a:hover {
    color: var(--pink);
}

button {
    border: none;
    background: linear-gradient(120deg, var(--pink), var(--purple));
    color: white;
    padding: 11px 18px;
    border-radius: 20px;
    cursor: pointer;
    font-weight: bold;
}

button:hover {
    opacity: .85;
}

main {
    max-width: 850px;
    margin: 30px auto;
    padding: 15px;
}

.section-title {
    color: var(--purple);
    margin-bottom: 20px;
    text-align: center;
}

.post {
    background: white;
    padding: 20px;
    margin-bottom: 22px;
    border-radius: 16px;
    box-shadow: 0 3px 15px #e7c6ee;
}

.post h3 {
    color: var(--pink);
    margin-bottom: 10px;
}

.post p {
    line-height: 1.6;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.post img, .post video {
    width: 100%;
    max-height: 500px;
    object-fit: contain;
    margin-top: 15px;
    border-radius: 12px;
    background: #f5f0f5;
}

.post a {
    display: inline-block;
    color: var(--purple);
    margin-top: 12px;
    overflow-wrap: anywhere;
    font-weight: bold;
}

.post-date {
    color: #999;
    font-size: 12px;
    margin-top: 12px;
}

#adminPanel {
    display: none;
    background: white;
    padding: 22px;
    border-radius: 16px;
    margin-bottom: 30px;
    box-shadow: 0 3px 15px #e7c6ee;
}

#adminPanel h2 {
    color: var(--purple);
    margin-bottom: 15px;
}

input, textarea {
    width: 100%;
    padding: 12px;
    margin: 8px 0 14px;
    border: 1px solid #e1b4e9;
    border-radius: 9px;
    font-family: inherit;
}

textarea {
    min-height: 110px;
    resize: vertical;
}

label {
    color: var(--purple);
    font-weight: bold;
    font-size: 14px;
}

.admin-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 12px;
}

.delete-btn {
    background: #555;
}

footer {
    text-align: center;
    padding: 25px;
    background: white;
    color: var(--purple);
    margin-top: 40px;
}

#loginArea {
    text-align: center;
    margin: 25px;
}

#coverPreview {
    width: 100%;
    max-height: 130px;
    object-fit: cover;
    border-radius: 10px;
    display: none;
    margin-bottom: 10px;
}

@media(max-width:600px) {
    .cover { height: 190px; }
    .cover-title { font-size: 25px; }
    .profile-pic {
        width: 95px;
        height: 95px;
    }
    main { margin: 15px auto; }
}
</style>
</head>

<body>

<header>

    <div class="cover">
        <img id="coverImage" alt="Website cover">
        <div class="cover-title" id="coverTitle">
            Welcome to My Little World ♡
        </div>
    </div>

    <div class="profile-area">
        <img id="profileImage"
        class="profile-pic"
        src="https://placehold.co/150x150/edb5ed/ffffff?text=ME"
        alt="Profile photo">

        <h1 id="siteName">My Personal Blog</h1>

        <p id="siteDescription">
            Lifestyle • Memories • Travel • Personal Portfolio
        </p>
    </div>

    <nav>
        <a href="#home">HOME</a>
        <a href="#posts">MY POSTS</a>
        <a href="#links">MY LINKS</a>
        <a href="#about">ABOUT ME</a>
    </nav>

</header>

<main id="home">

    <div id="loginArea">
        <button onclick="login()">OWNER LOGIN</button>
    </div>

    <!-- OWNER DASHBOARD -->

    <section id="adminPanel">

        <h2>♡ Owner Dashboard</h2>

        <h3>Website Settings</h3>

        <label>Website Name</label>
        <input id="editName" placeholder="Your website name">

        <label>Short Description</label>
        <input id="editDescription" placeholder="Your description">

        <label>Header Title</label>
        <input id="editTitle" placeholder="Welcome to my world">

        <label>Upload Header / Cover Photo</label>
        <input type="file" id="coverUpload" accept="image/*">

        <img id="coverPreview" alt="Cover preview">

        <label>Adjust Cover Position</label>
        <input type="range" id="coverPosition"
        min="0" max="100" value="50">

        <label>Adjust Cover Zoom</label>
        <input type="range" id="coverZoom"
        min="100" max="200" value="100">

        <label>Upload Profile Photo</label>
        <input type="file" id="profileUpload" accept="image/*">

        <button onclick="saveSettings()">SAVE WEBSITE SETTINGS</button>

        <hr style="margin:25px 0;border:1px solid #f2d4f4;">

        <h3>Create a New Post</h3>

        <label>Post Title</label>
        <input id="postTitle" placeholder="Give your post a title">

        <label>Write Something</label>
        <textarea id="postText"
        placeholder="Share your thoughts, stories and memories..."></textarea>

        <label>Upload Picture or Video</label>
        <input type="file" id="postFile"
        accept="image/*,video/mp4,video/webm,video/ogg">

        <label>Paste a Website or Social Media Link</label>
        <input id="postLink"
        type="url"
        placeholder="https://example.com">

        <button onclick="publishPost()">PUBLISH POST ♡</button>

        <div class="admin-actions">
            <button class="delete-btn" onclick="logout()">
                LOG OUT
            </button>
        </div>

        <p style="font-size:12px;color:#999;margin-top:15px;">
            Changes are saved in this browser only.
            This prototype does not provide secure online publishing.
        </p>

    </section>

    <section id="posts">

        <h2 class="section-title">♡ My Latest Posts ♡</h2>

        <div id="postContainer"></div>

    </section>

    <section id="links">

        <h2 class="section-title">♡ My Favorite Links ♡</h2>

        <div id="linkContainer"></div>

    </section>

    <section id="about" class="post">

        <h2 style="color:#a020f0;margin-bottom:12px;">
            About Me ♡
        </h2>

        <p id="aboutText">
                        Simple yet elegant, sweet yet captivating. 
			A kind heart with a charismatic soul, a 
			little charm, a touch of grace, and a talent for 
			making every moment special.I believe beauty shines brightest 
			through kindness, confidence, and being genuinely yourself. ♡
        </p>

    </section>

</main>

<footer>
    <p>Ash Queen</p>
    <p>© <span id="year"></span> My Personal Website</p>
</footer>

<script>

// ===================================
// BASIC WEBSITE STORAGE
// ===================================

const STORAGE_KEY = "myPersonalVlogData";

let data = JSON.parse(localStorage.getItem(STORAGE_KEY)) || {
    name: "My Personal Blog",
    description: "Lifestyle • Memories • Travel • Personal Portfolio",
    title: "Welcome to My Little World ♡",
    cover: "",
    profile: "",
    position: 50,
    zoom: 100,
    posts: []
};

let isAdmin = false;

// Change this password before using the prototype.
// IMPORTANT: A password stored in JavaScript is NOT secure.
const ADMIN_PASSWORD = "Aquabells.23";

function saveData() {
    try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
    } catch (error) {
        alert("Storage is full. Try using smaller photos or videos.");
    }
}

// ===================================
// DISPLAY WEBSITE SETTINGS
// ===================================

function renderSettings() {

    document.getElementById("siteName").textContent = data.name;
    document.getElementById("siteDescription").textContent = data.description;
    document.getElementById("coverTitle").textContent = data.title;

    const cover = document.getElementById("coverImage");

    if (data.cover) {
        cover.src = data.cover;
        cover.style.display = "block";
    } else {
        cover.style.display = "none";
    }

    cover.style.objectPosition = data.position + "% center";
    cover.style.transform = "scale(" + data.zoom / 100 + ")";

    if (data.profile) {
        document.getElementById("profileImage").src = data.profile;
    }

    document.getElementById("editName").value = data.name;
    document.getElementById("editDescription").value = data.description;
    document.getElementById("editTitle").value = data.title;
    document.getElementById("coverPosition").value = data.position;
    document.getElementById("coverZoom").value = data.zoom;
}

// ===================================
// PHOTO UPLOAD
// ===================================

function readImage(file, callback) {

    if (!file) return;

    if (!file.type.startsWith("image/")) {
        alert("Please select an image.");
        return;
    }

    const reader = new FileReader();

    reader.onload = function() {
        callback(reader.result);
    };

    reader.readAsDataURL(file);
}

document.getElementById("coverUpload").onchange = function() {

    const file = this.files[0];

    readImage(file, function(result) {

        data.cover = result;

        document.getElementById("coverPreview").src = result;
        document.getElementById("coverPreview").style.display = "block";

        renderSettings();
        saveData();

    });
};

document.getElementById("profileUpload").onchange = function() {

    readImage(this.files[0], function(result) {
        data.profile = result;
        renderSettings();
        saveData();
    });

};

// ===================================
// HEADER ADJUSTMENTS
// ===================================

document.getElementById("coverPosition").oninput = function() {

    data.position = Number(this.value);

    document.getElementById("coverImage").style.objectPosition =
        data.position + "% center";

};

document.getElementById("coverZoom").oninput = function() {

    data.zoom = Number(this.value);

    document.getElementById("coverImage").style.transform =
        "scale(" + data.zoom / 100 + ")";

};

// ===================================
// SAVE WEBSITE SETTINGS
// ===================================

function saveSettings() {

    data.name = document.getElementById("editName").value;
    data.description = document.getElementById("editDescription").value;
    data.title = document.getElementById("editTitle").value;

    saveData();
    renderSettings();

    alert("Website settings saved!");

}

// ===================================
// OWNER LOGIN
// ===================================

function login() {

    const password = prompt("Enter your owner password:");

    if (password === null) return;

    if (password === ADMIN_PASSWORD) {

        isAdmin = true;

        document.getElementById("adminPanel").style.display = "block";
        document.getElementById("loginArea").style.display = "none";

        renderPosts();

        alert("Welcome, Owner!");

    } else {
        alert("Incorrect password!");
    }

}

function logout() {

    isAdmin = false;

    document.getElementById("adminPanel").style.display = "none";
    document.getElementById("loginArea").style.display = "block";

}

// ===================================
// CREATE POSTS
// ===================================

function publishPost() {

    if (!isAdmin) return;

    const title = document.getElementById("postTitle").value.trim();
    const content = document.getElementById("postText").value.trim();
    const link = document.getElementById("postLink").value.trim();
    const file = document.getElementById("postFile").files[0];

    if (!title && !content && !link && !file) {
        alert("Please add something to your post.");
        return;
    }

    if (link) {
        try {
            const url = new URL(link);
            if (!["http:", "https:"].includes(url.protocol)) {
                throw new Error("Invalid link");
            }
        } catch {
            alert("Please enter a valid HTTP or HTTPS link.");
            return;
        }
    }

    function finishPost(media = "", type = "") {

        data.posts.unshift({
            id: Date.now(),
            title: title,
            content: content,
            link: link,
            media: media,
            type: type,
            date: new Date().toLocaleString()
        });

        saveData();
        renderPosts();

        document.getElementById("postTitle").value = "";
        document.getElementById("postText").value = "";
        document.getElementById("postLink").value = "";
        document.getElementById("postFile").value = "";

        alert("Your post has been published!");

    }

    if (file) {

        if (!file.type.startsWith("image/") &&
            !file.type.startsWith("video/")) {
            alert("Please upload an image or video.");
            return;
        }

        const reader = new FileReader();

        reader.onload = function() {
            finishPost(reader.result, file.type.startsWith("video/")
                ? "video" : "image");
        };

        reader.onerror = function() {
            alert("Unable to read this file.");
        };

        reader.readAsDataURL(file);

    } else {
        finishPost();
    }

}

// ===================================
// DISPLAY POSTS
// ===================================

function renderPosts() {

    const container = document.getElementById("postContainer");

    container.replaceChildren();

    if (data.posts.length === 0) {
        container.textContent = "No posts yet. Stay tuned! ♡";
        return;
    }

    data.posts.forEach(post => {

        const card = document.createElement("article");
        card.className = "post";

        const heading = document.createElement("h3");
        heading.textContent = post.title || "My Update";

        const paragraph = document.createElement("p");
        paragraph.textContent = post.content || "";

        card.appendChild(heading);

        if (post.content) {
            card.appendChild(paragraph);
        }

        if (post.media) {

            let media;

            if (post.type === "video") {
                media = document.createElement("video");
                media.controls = true;
                media.preload = "metadata";
            } else {
                media = document.createElement("img");
                media.alt = post.title || "Post image";
            }

            media.src = post.media;
            card.appendChild(media);

        }

        if (post.link) {

            const anchor = document.createElement("a");
            anchor.href = post.link;
            anchor.target = "_blank";
            anchor.rel = "noopener noreferrer";
            anchor.textContent = "♡ Visit this link";

            card.appendChild(anchor);

        }

        const date = document.createElement("div");
        date.className = "post-date";
        date.textContent = post.date;

        card.appendChild(date);

        if (isAdmin) {

            const deleteButton = document.createElement("button");
            deleteButton.className = "delete-btn";
            deleteButton.style.marginTop = "15px";
            deleteButton.textContent = "DELETE POST";

            deleteButton.onclick = function() {

                if (confirm("Delete this post?")) {

                    data.posts = data.posts.filter(item =>
                        item.id !== post.id
                    );

                    saveData();
                    renderPosts();

                }

            };

            card.appendChild(deleteButton);

        }

        container.appendChild(card);

    });

    renderLinks();

}

// ===================================
// DISPLAY CLICKABLE LINKS
// ===================================

function renderLinks() {

    const container = document.getElementById("linkContainer");

    container.replaceChildren();

    const links = data.posts.filter(post => post.link);

    if (!links.length) {
        container.textContent = "My links will appear here. ♡";
        return;
    }

    links.forEach(post => {

        const card = document.createElement("div");
        card.className = "post";

        const heading = document.createElement("h3");
        heading.textContent = post.title || "My Link";

        const anchor = document.createElement("a");
        anchor.href = post.link;
        anchor.target = "_blank";
        anchor.rel = "noopener noreferrer";
        anchor.textContent = "Open Link ↗";

        card.appendChild(heading);
        card.appendChild(anchor);

        container.appendChild(card);

    });

}

// ===================================
// INITIALIZE
// ===================================

document.getElementById("year").textContent = new Date().getFullYear();

renderSettings();
renderPosts();

</script>

</body>
</html>
