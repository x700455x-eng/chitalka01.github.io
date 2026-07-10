<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Защищенная Мини-Читалка</title>
    <style>
        /* Обнуление отступов и базовая настройка */
        * {
            box-sizing: border-box;
        }

        body {
            font-family: 'Georgia', serif;
            line-height: 1.6;
            margin: 0;
            padding: 0;
            background-color: #f4f1ea;
            color: #333;
            
            /* Центрирование всех основных блоков по горизонтали */
            display: flex;
            flex-direction: column;
            align-items: center;
            
            /* Запрет выделения текста */
            -webkit-user-select: none;
            -moz-user-select: none;
            -ms-user-select: none;
            user-select: none;
        }

        /* Панель управления */
        .controls {
            position: fixed;
            top: 0;
            width: 100%;
            background: #fff;
            padding: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            display: flex;
            justify-content: center; /* Центрирует кнопки внутри панели */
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

        /* Линия прогресса */
        .progress-container {
            position: fixed;
            top: 50px; /* Под панелью управления */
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

        /* Контейнер с текстом */
        .reader-container {
            margin-top: 120px; /* Отступ сверху, чтобы не перекрывалось панелью */
            margin-bottom: 50px;
            width: 90%;
            max-width: 700px;
            background: white;
            padding: 40px;
            box-shadow: 0 0 10px rgba(0,0,0,0.05);
            min-height: 80vh;
            /* Гарантируем центрирование */
            display: flex;
            flex-direction: column;
        }

        h1 { 
            text-align: center; 
            margin-top: 0;
        }
        
        p { 
            margin-bottom: 1.5em; 
        }

        /* Адаптивность для мобильных устройств */
        @media (max-width: 600px) {
            .reader-container { 
                padding: 20px; 
                width: 95%; 
            }
            .controls {
                gap: 8px;
            }
            button, select {
                padding: 6px 10px;
                font-size: 14px;
            }
        }
    </style>
</head>
<body oncontextmenu="return false;"> <!-- Отключаем правую кнопку мыши -->

    <div class="controls">
        <button onclick="changeFontSize(-2)">A-</button>
        <button onclick="changeFontSize(2)">A+</button>
        
        <select id="chapterSelect" onchange="goToChapter(this.value)">
            <!-- Главы загрузятся через JS -->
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
                title: "Глава 1: Начало пути",
                content: "<p>Теперь структура документа исправлена. Все элементы выровнены по центру.</p><p>Отсутствие тега head в предыдущей версии могло вызывать ошибки интерпретации браузером.</p>"
            },
            {
                title: "Глава 2: Чистый код",
                content: "<p>Благодаря использованию Flexbox в CSS, ваша читалка выглядит аккуратно на любых экранах.</p><p>Текст по-прежнему защищен от копирования.</p>"
            },
            {
                title: "Глава 3: Финал",
                content: "<p>Вы успешно дочитали эту демонстрационную версию.</p>"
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
            // Заполняем список глав
            bookData.forEach((chapter, index) => {
                const option = document.createElement('option');
                option.value = index;
                option.textContent = chapter.title;
                chapterSelect.appendChild(option);
            });
            render();
            setupProtection();
        }

        function render() {
            const chapter = bookData[currentChapterIndex];
            titleElem.textContent = chapter.title;
            bodyElem.innerHTML = chapter.content;
            textContent.style.fontSize = fontSize + 'px';
            chapterSelect.value = currentChapterIndex;
            
            // Прогресс-бар
            const progress = ((currentChapterIndex + 1) / bookData.length) * 100;
            progressBar.style.width = progress + '%';
            
            window.scrollTo(0, 0);
        }

        function nextChapter() { 
            if (currentChapterIndex < bookData.length - 1) { 
                currentChapterIndex++; 
                render(); 
            } 
        }
        
        function prevChapter() { 
            if (currentChapterIndex > 0) { 
                currentChapterIndex--; 
                render(); 
            } 
        }
        
        function goToChapter(index) { 
            currentChapterIndex = parseInt(index); 
            render(); 
        }
        
        function changeFontSize(delta) { 
            fontSize += delta; 
            if (fontSize < 12) fontSize = 12; 
            if (fontSize > 40) fontSize = 40; 
            render(); 
        }

        function setupProtection() {
            // Запрет горячих клавиш
            document.addEventListener('keydown', function(e) {
                if (e.ctrlKey && (e.key === 'c' || e.key === 'u' || e.key === 's' || e.key === 'p')) {
                    e.preventDefault();
                    return false;
                }
                if (e.key === 'F12' || (e.ctrlKey && e.shiftKey && e.key === 'I')) {
                    e.preventDefault();
                    return false;
                }
            });

            // Запрет перетаскивания
            document.addEventListener('dragstart', function(e) {
                e.preventDefault();
            });
        }

        init();
    </script>
</body>
</html>
