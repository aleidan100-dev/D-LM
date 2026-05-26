# D-LM <!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>VidFlow - تطبيق الفيديوهات القصيرة</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #ff0050;
            --secondary: #25f4ee;
            --dark: #0f0f0f;
            --light: #ffffff;
            --gray: #262626;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--dark);
            color: var(--light);
            overflow-x: hidden;
            direction: rtl;
        }

        #app {
            width: 100%;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .page {
            display: none;
            width: 100%;
            height: 100vh;
            position: absolute;
            top: 0;
            left: 0;
        }

        .page.active {
            display: flex;
            flex-direction: column;
        }

        .login-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 20px;
            width: 100%;
            max-width: 400px;
            padding: 30px;
            background: var(--gray);
            border-radius: 15px;
            margin: auto;
        }

        .login-container h1 {
            font-size: 48px;
            margin-bottom: 20px;
            color: var(--primary);
            animation: bounce 1s infinite;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        .header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 20px;
            background: var(--gray);
            border-bottom: 1px solid #333;
            width: 100%;
        }

        .header h1 {
            color: var(--primary);
            font-size: 24px;
        }

        .header-icons {
            display: flex;
            gap: 15px;
        }

        .icon-btn {
            background: none;
            border: none;
            font-size: 24px;
            cursor: pointer;
            transition: transform 0.2s;
        }

        .icon-btn:hover {
            transform: scale(1.2);
        }

        .input-field {
            width: 100%;
            padding: 12px;
            background: #1a1a1a;
            border: 1px solid #444;
            border-radius: 8px;
            color: var(--light);
            font-size: 14px;
        }

        .input-field:focus {
            outline: none;
            border-color: var(--primary);
        }

        .btn {
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
            transition: all 0.3s;
            font-weight: 600;
            width: 100%;
        }

        .btn-primary {
            background: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background: #ff1744;
            transform: translateY(-2px);
        }

        .btn-secondary {
            background: var(--gray);
            color: var(--light);
            border: 1px solid #444;
        }

        .btn-secondary:hover {
            background: #333;
        }

        .btn-danger {
            background: #d32f2f;
        }

        .btn-small {
            padding: 8px 16px;
            font-size: 14px;
            width: auto;
        }

        .text-center {
            text-align: center;
            color: #aaa;
        }

        .video-container {
            flex: 1;
            width: 100%;
            overflow-y: scroll;
            scroll-snap-type: y mandatory;
            padding-bottom: 60px;
        }

        .video-item {
            width: 100%;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            background: var(--dark);
            scroll-snap-align: start;
            position: relative;
            overflow: hidden;
        }

        .video-item video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .video-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.8), transparent);
            padding: 20px;
            width: 100%;
        }

        .video-info {
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            gap: 15px;
        }

        .video-title {
            font-size: 16px;
            font-weight: 600;
        }

        .video-author {
            font-size: 14px;
            color: #aaa;
        }

        .video-actions {
            display: flex;
            flex-direction: column;
            gap: 15px;
            align-items: center;
        }

        .action-btn {
            background: none;
            border: none;
            color: var(--light);
            font-size: 28px;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 5px;
        }

        .action-btn:hover {
            transform: scale(1.2);
        }

        .action-count {
            font-size: 12px;
            color: #aaa;
        }

        .bottom-nav {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            display: flex;
            justify-content: space-around;
            background: var(--gray);
            border-top: 1px solid #333;
            padding: 10px 0;
            z-index: 100;
        }

        .nav-btn {
            background: none;
            border: none;
            color: #aaa;
            font-size: 16px;
            cursor: pointer;
            padding: 10px 15px;
            flex: 1;
        }

        .nav-btn.active {
            color: var(--primary);
        }

        .search-header {
            display: flex;
            gap: 10px;
            padding: 15px;
            background: var(--gray);
        }

        .search-input {
            flex: 1;
            padding: 10px 15px;
            background: #1a1a1a;
            border: 1px solid #444;
            border-radius: 20px;
            color: var(--light);
        }

        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 10px;
            padding: 15px;
            flex: 1;
            overflow-y: auto;
        }

        .video-thumbnail {
            width: 100%;
            aspect-ratio: 9/16;
            background: #222;
            border-radius: 8px;
            overflow: hidden;
            cursor: pointer;
            position: relative;
        }

        .video-thumbnail:hover {
            transform: scale(1.05);
        }

        .video-thumbnail img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .profile-container {
            flex: 1;
            overflow-y: auto;
            padding-bottom: 80px;
        }

        .profile-header {
            background: var(--gray);
            padding: 30px;
            text-align: center;
        }

        .avatar {
            font-size: 80px;
            margin-bottom: 15px;
        }

        .profile-stats {
            display: flex;
            justify-content: space-around;
            margin-top: 20px;
        }

        .stat span {
            display: block;
            font-size: 20px;
            font-weight: 600;
            color: var(--primary);
        }

        .messages-container {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
        }

        .messages-list {
            display: flex;
            flex-direction: column;
            gap: 15px;
        }

        .message-item {
            display: flex;
            gap: 15px;
            padding: 15px;
            background: var(--gray);
            border-radius: 10px;
        }

        .upload-container {
            flex: 1;
            display: flex;
            flex-direction: column;
            gap: 20px;
            padding: 30px;
            align-items: center;
        }

        textarea {
            resize: vertical;
            min-height: 100px;
            width: 100%;
        }

        .ad-overlay {
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.8);
            display: flex;
            align-items: center;
            justify-content: center;
            z-index: 1000;
        }

        .ad-overlay.hidden {
            display: none;
        }

        .ad-container {
            background: var(--gray);
            padding: 30px;
            border-radius: 15px;
            text-align: center;
            max-width: 400px;
        }

        ::-webkit-scrollbar {
            width: 8px;
        }

        ::-webkit-scrollbar-thumb {
            background: var(--primary);
            border-radius: 4px;
        }
    </style>
</head>
<body>
    <div id="app">
        <!-- صفحة تسجيل الدخول -->
        <div id="loginPage" class="page active">
            <div class="login-container">
                <h1>🎬 VidFlow</h1>
                <input type="text" id="username" placeholder="اسم المستخدم" class="input-field">
                <button onclick="login()" class="btn btn-primary">دخول</button>
                <p class="text-center">أو جرب بدون تسجيل</p>
                <button onclick="skipLogin()" class="btn btn-secondary">متابعة كضيف</button>
            </div>
        </div>

        <!-- الصفحة الرئيسية -->
        <div id="homePage" class="page">
            <div class="header">
                <h1>🎬 VidFlow</h1>
                <div class="header-icons">
                    <button onclick="goToSearch()" class="icon-btn">🔍</button>
                    <button onclick="goToProfile()" class="icon-btn">👤</button>
                </div>
            </div>
            <div id="videoContainer" class="video-container"></div>
            <div class="bottom-nav">
                <button onclick="goToHome()" class="nav-btn active">🏠 الرئيسية</button>
                <button onclick="goToExplore()" class="nav-btn">🔥 استكشاف</button>
                <button onclick="goToUpload()" class="nav-btn">➕ رفع</button>
                <button onclick="goToMessages()" class="nav-btn">💬 الرسائل</button>
                <button onclick="goToProfile()" class="nav-btn">👤 الملف</button>
            </div>
        </div>

        <!-- صفحة البحث -->
        <div id="searchPage" class="page">
            <div class="search-header">
                <input type="text" id="searchInput" placeholder="ابحث عن فيديوهات..." class="search-input" onkeyup="searchVideos()">
                <button onclick="goToHome()" class="btn btn-small">رجوع</button>
            </div>
            <div id="searchResults" class="video-grid"></div>
        </div>

        <!-- صفحة رفع الفيديو -->
        <div id="uploadPage" class="page">
            <div class="upload-container">
                <h2>رفع فيديو جديد</h2>
                <input type="file" id="videoInput" accept="video/*" class="input-field">
                <input type="text" id="videoTitle" placeholder="عنوان الفيديو" class="input-field">
                <textarea id="videoDesc" placeholder="وصف الفيديو" class="input-field"></textarea>
                <button onclick="uploadVideo()" class="btn btn-primary">رفع الفيديو</button>
                <button onclick="goToHome()" class="btn btn-secondary">إلغاء</button>
            </div>
        </div>

        <!-- صفحة الملف الشخصي -->
        <div id="profilePage" class="page">
            <div class="profile-container">
                <div class="profile-header">
                    <div class="avatar">👤</div>
                    <h2 id="profileName">المستخدم</h2>
                    <p id="profileUsername">@user</p>
                    <div class="profile-stats">
                        <div class="stat">
                            <span id="followerCount">0</span>
                            <p>متابعون</p>
                        </div>
                        <div class="stat">
                            <span id="followingCount">0</span>
                            <p>متابعة</p>
                        </div>
                        <div class="stat">
                            <span id="videoCount">0</span>
                            <p>فيديوهات</p>
                        </div>
                    </div>
                </div>
                <div style="padding: 20px;">
                    <h3>فيديوهاتي</h3>
                    <div id="myVideos" class="video-grid"></div>
                </div>
                <button onclick="logout()" class="btn btn-danger">تسجيل الخروج</button>
                <button onclick="goToHome()" class="btn btn-secondary">رجوع</button>
            </div>
        </div>

        <!-- صفحة الرسائل -->
        <div id="messagesPage" class="page">
            <div class="messages-container">
                <h2>الرسائل 💬</h2>
                <div id="messagesList" class="messages-list"></div>
                <button onclick="goToHome()" class="btn btn-secondary">رجوع</button>
            </div>
        </div>

        <!-- صفحة الاستكشاف -->
        <div id="explorePage" class="page">
            <h2 style="padding: 20px;">🔥 الفيديوهات الشهيرة</h2>
            <div id="exploreVideos" class="video-grid"></div>
            <button onclick="goToHome()" class="btn btn-secondary">رجوع</button>
        </div>

        <!-- الإعلان -->
        <div id="adOverlay" class="ad-overlay hidden">
            <div class="ad-container">
                <h3>🎯 إعلان</h3>
                <p style="margin: 15px 0; color: #aaa;">اشترك الآن واحصل على عرض خاص!</p>
                <button onclick="closeAd()" class="btn btn-primary">إغلاق الإعلان</button>
            </div>
        </div>
    </div>

    <script>
        let currentUser = null;
        let videos = [
            {
                id: 1,
                title: "رقصة جميلة 💃",
                author: "أحمد",
                thumbnail: "https://via.placeholder.com/150x250/ff0050/ffffff?text=Video+1",
                url: "https://www.w3schools.com/html/mov_bbb.mp4",
                likes: 1200,
                comments: 45,
                shares: 123,
                liked: false
            },
            {
                id: 2,
                title: "نصيحة مهمة 💡",
                author: "فاطمة",
                thumbnail: "https://via.placeholder.com/150x250/25f4ee/000000?text=Video+2",
                url: "https://www.w3schools.com/html/movie.mp4",
                likes: 850,
                comments: 32,
                shares: 98,
                liked: false
            },
            {
                id: 3,
                title: "طبخة سهلة 🍕",
                author: "محمد",
                thumbnail: "https://via.placeholder.com/150x250/ffd700/000000?text=Video+3",
                url: "https://www.w3schools.com/html/mov_bbb.mp4",
                likes: 2100,
                comments: 78,
                shares: 234,
                liked: false
            },
            {
                id: 4,
                title: "تمرين رياضي 💪",
                author: "علي",
                thumbnail: "https://via.placeholder.com/150x250/00ff00/000000?text=Video+4",
                url: "https://www.w3schools.com/html/movie.mp4",
                likes: 567,
                comments: 23,
                shares: 45,
                liked: false
            },
            {
                id: 5,
                title: "سفر وتصوير 📸",
                author: "ليلى",
                thumbnail: "https://via.placeholder.com/150x250/ff69b4/ffffff?text=Video+5",
                url: "https://www.w3schools.com/html/mov_bbb.mp4",
                likes: 3400,
                comments: 156,
                shares: 512,
                liked: false
            }
        ];

        let users = {
            "أحمد": { followers: 1200, following: 450, videos: 23 },
            "فاطمة": { followers: 2100, following: 230, videos: 45 },
            "محمد": { followers: 890, following: 340, videos: 18 },
            "علي": { followers: 1900, following: 560, videos: 34 },
            "ليلى": { followers: 3200, following: 180, videos: 67 }
        };

        function login() {
            const username = document.getElementById("username").value.trim();
            if (username === "") {
                alert("الرجاء إدخال اسم مستخدم!");
                return;
            }
            currentUser = { name: username, followers: 0, following: 0 };
            localStorage.setItem("currentUser", JSON.stringify(currentUser));
            goToHome();
        }

        function skipLogin() {
            currentUser = { name: "ضيف", followers: 0, following: 0 };
            goToHome();
        }

        function logout() {
            currentUser = null;
            localStorage.removeItem("currentUser");
            goToLogin();
        }

        function goToPage(pageId) {
            document.querySelectorAll(".page").forEach(p => p.classList.remove("active"));
            document.getElementById(pageId).classList.add("active");
        }

        function goToHome() {
            goToPage("homePage");
            updateNav("homePage");
            loadVideos();
            showAd();
        }

        function goToSearch() {
            goToPage("searchPage");
        }

        function goToUpload() {
            goToPage("uploadPage");
        }

        function goToMessages() {
            goToPage("messagesPage");
            loadMessages();
        }

        function goToProfile() {
            goToPage("profilePage");
            updateProfile();
        }

        function goToExplore() {
            goToPage("explorePage");
            loadExplore();
        }

        function goToLogin() {
            goToPage("loginPage");
        }

        function updateNav(pageId) {
            const mapping = {
                "homePage": 0, "explorePage": 1, "uploadPage": 2, "messagesPage": 3, "profilePage": 4
            };
            const navBtns = document.querySelectorAll(".nav-btn");
            navBtns.forEach(b => b.classList.remove("active"));
            if (mapping[pageId] !== undefined) {
                navBtns[mapping[pageId]].classList.add("active");
            }
        }

        function loadVideos() {
            const container = document.getElementById("videoContainer");
            container.innerHTML = "";
            videos.forEach(v => {
                const div = document.createElement("div");
                div.className = "video-item";
                div.innerHTML = `
                    <video src="${v.url}" controls playsinline></video>
                    <div class="video-overlay">
                        <div class="video-info">
                            <div>
                                <div class="video-title">${v.title}</div>
                                <div class="video-author">@${v.author}</div>
                            </div>
                            <div class="video-actions">
                                <button class="action-btn" onclick="toggleLike(${v.id})">
                                    <span id="like-${v.id}">❤️</span>
                                    <span class="action-count" id="count-${v.id}">${v.likes}</span>
                                </button>
                                <button class="action-btn" onclick="alert('تع
                                
بب
