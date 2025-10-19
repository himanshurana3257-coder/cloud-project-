<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mini Google Drive</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="app-container">
        <header>
            <h1>☁ Mini Google Drive</h1>
        </header>

        <!-- Upload Section -->
        <section class="upload-section">
            <input type="file" id="fileInput">
            <button id="uploadBtn">Upload File</button>
            <div class="progress-container">
                <div class="progress-bar" id="progressBar"></div>
            </div>
        </section>

        <!-- File Listing Section -->
        <section class="file-section">
            <h2>Files in Cloud</h2>
            <div id="fileList" class="file-list"></div>
        </section>
    </div>

    <!-- Firebase SDKs -->
    <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.22.2/firebase-storage.js"></script>
    <script src="app.js"></script>
</body>
</html>
htmlcss




body {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
    color: #fff;
    margin: 0;
    padding: 0;
}

.app-container {
    max-width: 900px;
    margin: 50px auto;
    padding: 30px;
}

header h1 {
    text-align: center;
    font-size: 2.5em;
    margin-bottom: 40px;
    color: #00ffe0;
    text-shadow: 0 0 10px #00ffe0;
}

.upload-section {
    background: rgba(255,255,255,0.05);
    border: 2px solid #00ffe0;
    border-radius: 20px;
    padding: 30px;
    text-align: center;
}

.upload-section input[type="file"] {
    margin-bottom: 20px;
}

.upload-section button {
    padding: 12px 25px;
    border: none;
    border-radius: 10px;
    background: #00ffe0;
    color: #000;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.3s ease;
}

.upload-section button:hover {
    background: #00c9a7;
    transform: scale(1.05);
}

.progress-container {
    width: 100%;
    background: rgba(255,255,255,0.1);
    border-radius: 10px;
    margin-top: 20px;
    height: 10px;
    overflow: hidden;
}

.progress-bar {
    width: 0%;
    height: 100%;
    background: #00ffe0;
    transition: width 0.3s ease;
}

.file-section h2 {
    text-align: center;
    margin-bottom: 20px;
    font-size: 2em;
    color: #00ffe0;
    text-shadow: 0 0 5px #00ffe0;
}

.file-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 20px;
}

.file-card {
    background: rgba(255,255,255,0.05);
    padding: 20px;
    border-radius: 15px;
    text-align: center;
    transition: all 0.3s ease;
    box-shadow: 0 0 10px rgba(0,255,224,0.2);
    backdrop-filter: blur(10px);
}

.file-card:hover {
    background: rgba(0,255,224,0.1);
    box-shadow: 0 0 25px #00ffe0;
    transform: translateY(-5px);
}

.file-card span {
    display: block;
    margin-bottom: 15px;
    font-weight: bold;
    word-wrap: break-word;
}

.file-card a {
    text-decoration: none;
    color: #000;
    background: #00ffe0;
    padding: 8px 15px;
    border-radius: 8px;
    font-weight: bold;
    transition: all 0.3s ease;
}

.file-card a:hover {
    background: #00c9a7;
    transform: scale(1.05);
}
javescript code 
// Firebase configuration
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
};

// Initialize Firebase
const app = firebase.initializeApp(firebaseConfig);
const storage = firebase.storage();

const fileInput = document.getElementById('fileInput');
const uploadBtn = document.getElementById('uploadBtn');
const fileList = document.getElementById('fileList');
const progressBar = document.getElementById('progressBar');

// Upload button click
uploadBtn.addEventListener('click', () => {
    if (fileInput.files.length === 0) {
        alert("Please select a file!");
        return;
    }
    uploadFile(fileInput.files[0]);
});

// Upload file function
function uploadFile(file) {
    const storageRef = storage.ref('files/' + file.name);
    const uploadTask = storageRef.put(file);

    uploadTask.on('state_changed', (snapshot) => {
        const progress = (snapshot.bytesTransferred / snapshot.totalBytes) * 100;
        progressBar.style.width = progress + '%';
    }, (error) => console.error(error),
    () => {
        alert("File uploaded successfully!");
        progressBar.style.width = '0%';
        listFiles();
    });
}

// List files dynamically
function listFiles() {
    fileList.innerHTML = "";
    const listRef = storage.ref('files');

    listRef.listAll().then(res => {
        res.items.forEach(itemRef => {
            itemRef.getDownloadURL().then(url => {
                const card = document.createElement('div');
                card.classList.add('file-card');
                card.innerHTML = `
                    <span>${itemRef.name}</span>
                    <a href="${url}" target="_blank">Download</a>
                `;
                fileList.appendChild(card);
            });
        });
    }).catch(err => console.error(err));
}

// Load files on page load
listFiles();
