<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Мир мультфильмов 🎬</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            color: #333;
            padding: 20px;
            max-width: 1000px;
            margin: 0 auto;
        }
        header {
            text-align: center;
            padding: 40px 20px;
            background: #6a11cb;
            background: linear-gradient(to right, #6a11cb, #2575fc);
            color: white;
            border-radius: 20px;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }
        h1 {
            font-size: 3em;
            margin-bottom: 10px;
        }
        h2 {
            color: #2575fc;
            margin: 25px 0 15px;
            padding-bottom: 10px;
            border-bottom: 3px dashed #6a11cb;
        }
        .tagline {
            font-size: 1.2em;
            opacity: 0.9;
        }
        section {
            background: white;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.05);
        }
        ul {
            list-style: none;
            padding-left: 20px;
        }
        li {
            padding: 12px;
            margin-bottom: 10px;
            background: #f8f9ff;
            border-left: 5px solid #6a11cb;
            border-radius: 8px;
            transition: transform 0.2s;
        }
        li:hover {
            transform: translateX(10px);
            background: #eef2ff;
        }
        .emoji {
            font-size: 1.3em;
            margin-right: 10px;
        }
        .quote {
            font-style: italic;
            background: #fff9e6;
            padding: 20px;
            border-radius: 10px;
            border-left: 5px solid #ffcc00;
            margin: 15px 0;
        }
        .char-list {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            margin-top: 15px;
        }
        .char {
            background: #e6f7ff;
            padding: 12px 20px;
            border-radius: 50px;
            border: 2px solid #2575fc;
        }
        footer {
            text-align: center;
            padding: 25px;
            margin-top: 30px;
            color: #666;
            border-top: 2px dashed #ccc;
        }
        @media (max-width: 768px) {
            h1 { font-size: 2.2em; }
            section { padding: 20px; }
        }
    </style>
</head>
<body>
    <header>
        <h1>🍿 Мир мультфильмов 🎬</h1>
        <p class="tagline">Только текст, факты и настроение через смайлики! Без фото 😊</p>
    </header>

    <section>
        <h2>📺 Популярные мультсериалы</h2>
        <ul>
            <li><span class="emoji">🐺🐰</span> <strong>«Ну, погоди!»</strong> — погоня Волка за Зайцем. Вышло 20+ выпусков. Классика советской анимации!</li>
            <li><span class="emoji">🔫🐱</span> <strong>«Том и Джерри»</strong> — вечная война кота и мыши. Без слов, но с кучей смеха 😂.</li>
            <li><span class="emoji">🟡🔵</span> <strong>«Спанч Боб»</strong> — житель Бикини Боттом, работающий в «Красти Крабе». Ананасовый дом 🍍.</li>
            <li><span class="emoji">👽📡</span> <strong>«Инопланетянин» (Ben 10)</strong> — парень с часами Омнитрикс, превращающийся в инопланетян.</li>
        </ul>
    </section>

    <section>
        <h2>🎬 Цитаты из мультиков</h2>
        <div class="quote">«Ну, заяц, погоди!» 😠 — Волк</div>
        <div class="quote">«Кто ж так строит?» 🏗️ — Бараш (Смешарики)</div>
        <div class="quote">«Я готов! Я готов!» 🔥 — Спанч Боб</div>
        <div class="quote">«Бесконечность — не предел!» 🚀 — Базз Лайтер (История игрушек)</div>
    </section>

    <section>
        <h2>👥 Персонажи</h2>
        <div class="char-list">
            <div class="char">Волк 🐺</div>
            <div class="char">Заяц 🐰</div>
            <div class="char">Том 🐱</div>
            <div class="char">Джерри 🐭</div>
            <div class="char">Спанч Боб 🧽</div>
            <div class="char">Бен 10 👦</div>
            <div class="char">Миньоны 🟡</div>
            <div class="char">Микки Маус 🐭</div>
        </div>
    </section>

    <section>
        <h2>📊 Факты</h2>
        <ul>
            <li><span class="emoji">🇷🇺</span> Первый советский мультфильм — «Каток» (1927).</li>
            <li><span class="emoji">⏱️</span> Самый короткий мультфильм длится 1 секунду («Кот-рыболов» не считается).</li>
            <li><span class="emoji">🎵</span> Многие мультфильмы Диснея основаны на сказках братьев Гримм.</li>
            <li><span class="emoji">🤖</span> Первый полнометражный компьютерный мультфильм — «История игрушек» (1995).</li>
        </ul>
    </section>

    <footer>
        <p>Сайт создан для фанатов мультфильмов 🎨</p>
        <p>Текст + смайлики = достаточно! 😄✨</p>
        <p>2025 · Мир мультфильмов</p>
    </footer>
</body>
</html>
