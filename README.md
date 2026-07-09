# chitalka01.github.io
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Защищенная Мини-Читалка</title>
    <style>
        /* ... (предыдущие стили остаются) ... */
        body {
            font-family: 'Georgia', serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f4f1ea;
            color: #333;
            display: flex;
            flex-direction: column;
            align-items: center;
            
            /* УРОВЕНЬ 1: Запрет выделения текста через CSS */
            -webkit-user-select: none;  /* Safari */
            -moz-user-select: none;     /* Firefox */
            -ms-user-select: none;      /* IE10+/Edge */
            user-select: none;          /* Standard */
        }

        .controls {
            position: fixed;
            top: 0;
            width: 100%;
            background: #fff;
            padding: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
            z-index: 100;
        }

        button, select {
            padding: 8px 12px;
            cursor: pointer;
            border: 1px solid #ccc;
            background: #fff;
            border-radius: 4px;
        }

        .progress-container {
            position: fixed;
            top: 50px;
            width: 100%;
            height: 5px;
            background: #ddd;
            z-index: 100;
        }

        .progress-bar {
            height: 100%;
            background: #4caf50;
            width: 0%;
            transition: width 0.3s ease;
        }

        .reader-container {
            margin-top: 120px;
            margin-bottom: 50px;
            width: 90%;
            max-width: 700px;
            background: white;
            padding: 40px;
            box-shadow: 0 0 10px rgba(0,0,0,0.05);
            min-height: 80vh;
        }

        h1 { text-align: center; }
        p { margin-bottom: 1.5em; }

        @media (max-width: 600px) {
            .reader-container { padding: 20px; width: 95%; }
        }
    </style>
</head>
<body oncontextmenu="return false;"> <!-- УРОВЕНЬ 2: Отключаем правую кнопку мыши прямо в body -->

    <div class="controls">
        <button onclick="changeFontSize(-2)">A-</button>
        <button onclick="changeFontSize(2)">A+</button>
        
        <select id="chapterSelect" onchange="goToChapter(this.value)">
        </select>

        <button onclick="prevChapter()">← Назад</button>
        <button onclick="nextChapter()">Вперед →</button>
    </div>

    <div class="progress-container">
        <div class="progress-bar" id="progressBar"></div>
    </div>

    <div class="reader-container" id="textContent">
        <h1 id="chapterTitle">Загрузка...</h1>
        <div id="chapterBody"></div>
    </div>

    <script>
        // Данные книги
        const bookData = [
            {
                title: "Глава 1: Секретный текст",
                content: "<p>Этот текст защищен от простого копирования. Попробуйте выделить его мышкой или нажать правую кнопку.</p><p>Но помните: если вы программист, вы всё равно найдете способ!</p>"
            },
            {
                title: "Глава 2: Конец защиты",
                content: "<p>Вы можете отключить JavaScript в браузере, и вся эта защита мгновенно перестанет работать.</p>"
            }
        ];

        let currentChapterIndex = 0;
        let fontSize = 18;

        const titleElem = document.getElementById('chapterTitle');
        const bodyElem = document.getElementById('chapterBody');
        const chapterSelect = document.getElementById('chapterSelect');
        const progressBar = document.getElementById('progressBar');
        const textContent = document.getElementById('textContent');

        function init() {
            bookData.forEach((chapter, index) => {
                const option = document.createElement('option');
                option.value = index;
                option.textContent = chapter.title;
                chapterSelect.appendChild(option);
            });
            render();
            setupProtection(); // Запускаем защиту
        }

        function render() {
            const chapter = bookData[currentChapterIndex];
            titleElem.textContent = chapter.title;
            bodyElem.innerHTML = chapter.content;
            textContent.style.fontSize = fontSize + 'px';
            chapterSelect.value = currentChapterIndex;
            const progress = ((currentChapterIndex + 1) / bookData.length) * 100;
            progressBar.style.width = progress + '%';
            window.scrollTo(0, 0);
        }

        function nextChapter() { if (currentChapterIndex < bookData.length - 1) { currentChapterIndex++; render(); } }
        function prevChapter() { if (currentChapterIndex > 0) { currentChapterIndex--; render(); } }
        function goToChapter(index) { currentChapterIndex = parseInt(index); render(); }
        function changeFontSize(delta) { fontSize += delta; if (fontSize < 12) fontSize = 12; if (fontSize > 40) fontSize = 40; render(); }

        // --- СИСТЕМА ЗАЩИТЫ ---
        function setupProtection() {
            // УРОВЕНЬ 3: Запрет горячих клавиш
            document.addEventListener('keydown', function(e) {
                // Запрещаем Ctrl+C (Copy), Ctrl+U (View Source), Ctrl+S (Save), Ctrl+P (Print)
                if (e.ctrlKey && (e.key === 'c' || e.key === 'u' || e.key === 's' || e.key === 'p')) {
                    e.preventDefault();
                    alert("Копирование запрещено!");
                    return false;
                }
                
                // Запрещаем F12 (DevTools) и Ctrl+Shift+I (Inspect)
                if (e.key === 'F12' || (e.ctrlKey && e.shiftKey && e.key === 'I')) {
                    e.preventDefault();
                    alert("Инструменты разработчика заблокированы!");
                    return false;
                }
            });

            // Дополнительно: запрет перетаскивания текста (drag and drop)
            document.addEventListener('dragstart', function(e) {
                e.preventDefault();
            });
        }

        init();
    </script>
</body>
</html>
