[index.html](https://github.com/user-attachments/files/23260512/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Varya! 💖</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600&family=Playfair+Display:wght@400;500;600&family=Source+Sans+Pro:wght@300;400;600&display=swap" rel="stylesheet">
</head>
<body>
    <!-- Лоадер -->
    <div id="loader" class="loader">
        <div class="loader-content">
            <div class="loader-spinner"></div>
            <p>Загружается журнал...</p>
        </div>
    </div>

    <!-- Навигация -->
    <nav class="magazine-nav">
        <div class="nav-content">
            <div class="nav-logo">VARYA • 2024</div>
            <button class="mobile-menu-btn">☰</button>
            <div class="nav-menu">
                <button class="nav-btn active" data-page="cover">Обложка</button>
                <button class="nav-btn" data-page="greeting">Поздравление</button>
                <button class="nav-btn" data-page="family">Семья</button>
                <button class="nav-btn" data-page="name">Имя Варя</button>
                <button class="nav-btn" data-page="wanted">Разыскивается</button>
                <button class="nav-btn" data-page="friendship">Дружба</button>
                <button class="nav-btn" data-page="meaning">Значение имени</button>
                <button class="nav-btn" data-page="home">Дом</button>
                <button class="nav-btn" data-page="eyes">Глаза</button>
                <button class="nav-btn" data-page="google">Поиск</button>
                <button class="nav-btn" data-page="character">Характер</button>
            </div>
        </div>
    </nav>

    <!-- Основной контент -->
    <main class="magazine-container">
        <!-- Страница 1: Обложка -->
        <section id="cover" class="magazine-page active">
            <div class="cover-content">
                <div class="photo-collage">
                    <div class="collage-item large" style="background-image: url('photos/cover1.jpg')"></div>
                    <div class="collage-item small" style="background-image: url('photos/cover2.jpg')"></div>
                    <div class="collage-item small" style="background-image: url('photos/cover3.jpg')"></div>
                    <div class="collage-item medium" style="background-image: url('photos/cover4.jpg')"></div>
                </div>
                <div class="cover-title">
                    <h1>HAPPY BIRTHDAY</h1>
                    <div class="subtitle">VARYA</div>
                    <div class="cover-date">SPECIAL EDITION</div>
                </div>
            </div>
        </section>

        <!-- Страница 2: Поздравление -->
        <section id="greeting" class="magazine-page">
            <div class="page-content">
                <div class="two-column-layout">
                    <div class="column photo-column">
                        <div class="photo-frame">
                            <div class="photo-placeholder" style="background-image: url('photos/greeting1.jpg')">
                                <div class="photo-overlay">Фото Варя</div>
                            </div>
                        </div>
                    </div>
                    <div class="column text-column">
                        <h2>Кто эта девушка?</h2>
                        <p class="lead">Это человек, с которым каждому будет комфортно, в каком бы состоянии тот ни находился.</p>
                        <p>Она всегда готова помочь, поддержать и выслушать. Не существует более искренней девушки, чем Варя.</p>
                        <div class="highlight-box">
                            <p>С ней можно не бояться показать себя настоящим - эта девушка никогда не осудит, а примет тебя таким, какой ты есть.</p>
                        </div>
                        <p>Варя вдохновляет на совершенствование и учит действовать так, как чувствует сердце.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 3: Семейные воспоминания -->
        <section id="family" class="magazine-page">
            <div class="page-content">
                <h2 class="page-title">Наши воспоминания</h2>
                <div class="memories-grid">
                    <div class="memory-item">
                        <div class="memory-photo" style="background-image: url('photos/family1.jpg')"></div>
                        <div class="memory-text">
                            <h3>Тот самый день...</h3>
                            <p>Когда мы поняли, что вместе можем всё</p>
                        </div>
                    </div>
                    <div class="memory-item">
                        <div class="memory-photo" style="background-image: url('photos/family2.jpg')"></div>
                        <div class="memory-text">
                            <h3>Незабываемые моменты</h3>
                            <p>Смех, который слышен был всем вокруг</p>
                        </div>
                    </div>
                    <div class="memory-item">
                        <div class="memory-photo" style="background-image: url('photos/family3.jpg')"></div>
                        <div class="memory-text">
                            <h3>Семейные традиции</h3>
                            <p>То, что делает нас особенными</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 4: Имя Варя -->
        <section id="name" class="magazine-page">
            <div class="page-content">
                <h2 class="page-title">В А Р Я</h2>
                <div class="name-acrostic">
                    <div class="letter-block">
                        <div class="letter">В</div>
                        <div class="letter-meaning">Восхитительная - такой, как ты, свет не видывал</div>
                    </div>
                    <div class="letter-block">
                        <div class="letter">А</div>
                        <div class="letter-meaning">Ахеренная лучшая сестра на свете</div>
                    </div>
                    <div class="letter-block">
                        <div class="letter">Р</div>
                        <div class="letter-meaning">Редкой красоты душа и внешность</div>
                    </div>
                    <div class="letter-block">
                        <div class="letter">Я</div>
                        <div class="letter-meaning">Яркая звезда в нашей жизни</div>
                    </div>
                </div>
                <div class="name-photos">
                    <div class="name-photo" style="background-image: url('photos/name1.jpg')"></div>
                    <div class="name-photo" style="background-image: url('photos/name2.jpg')"></div>
                </div>
            </div>
        </section>

        <!-- Страница 5: Разыскивается -->
        <section id="wanted" class="magazine-page">
            <div class="page-content">
                <div class="wanted-poster">
                    <div class="wanted-header">
                        <h1>РАЗЫСКИВАЕТСЯ</h1>
                        <h2>ПРЕСТУПНИЦА: самая лучшая девочка!</h2>
                        <h3>ОСОБО ОПАСНА!</h3>
                    </div>
                    
                    <div class="wanted-content">
                        <div class="wanted-photo" style="background-image: url('photos/wanted1.jpg')">
                            <div class="photo-label">ФОТОГРАФИЯ ПРЕСТУПНИЦЫ</div>
                        </div>
                        
                        <div class="wanted-details">
                            <h4>Преступление: слишком хороша</h4>
                            <div class="details-list">
                                <div class="detail-item">
                                    <span class="label">Пол:</span>
                                    <span class="value">женский</span>
                                </div>
                                <div class="detail-item">
                                    <span class="label">Рост:</span>
                                    <span class="value">167 см</span>
                                </div>
                                <div class="detail-item">
                                    <span class="label">Цвет глаз:</span>
                                    <span class="value">зеленый</span>
                                </div>
                                <div class="detail-item">
                                    <span class="label">Цвет волос:</span>
                                    <span class="value">русый</span>
                                </div>
                                <div class="detail-item">
                                    <span class="label">Вес:</span>
                                    <span class="value">а это секрет, она и так худая</span>
                                </div>
                            </div>
                            <div class="wanted-reward">
                                <p>НАГРАДА: бесконечная любовь и обнимашки!</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 6: Дружба -->
        <section id="friendship" class="magazine-page">
            <div class="page-content">
                <div class="friendship-layout">
                    <div class="friendship-text">
                        <h2>Дружба это...</h2>
                        <h3>friendship is...</h3>
                        <div class="friendship-quote">
                            <p>Быть рядом всегда...</p>
                            <p>To be always there...</p>
                        </div>
                        <div class="friendship-description">
                            <p>Даже когда километры разделяют, сердце знает - твоя поддержка всегда со мной.</p>
                        </div>
                    </div>
                    <div class="friendship-photos">
                        <div class="friendship-photo main" style="background-image: url('photos/friendship1.jpg')"></div>
                        <div class="friendship-photo small" style="background-image: url('photos/friendship2.jpg')"></div>
                        <div class="friendship-photo small" style="background-image: url('photos/friendship3.jpg')"></div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 7: Значение имени -->
        <section id="meaning" class="magazine-page">
            <div class="page-content">
                <div class="meaning-layout">
                    <div class="meaning-header">
                        <h1>ВАРВАРА</h1>
                        <div class="name-subtitle">нежное и прекрасное</div>
                    </div>
                    
                    <div class="meaning-content">
                        <div class="meaning-text">
                            <p>Имя Варвара имеет древнегреческие корни и означает "чужестранка", "дикарка". Но в современном понимании это имя ассоциируется с чем-то прекрасным и необычным.</p>
                            
                            <p>Варвара - это девушка с сильным характером и добрым сердцем. Она сочетает в себе нежность и решительность, мягкость и твердость принципов.</p>
                            
                            <div class="meaning-highlight">
                                <p>Обладательницы этого имени часто бывают творческими личностями с богатым внутренним миром и уникальным взглядом на жизнь.</p>
                            </div>
                            
                            <p>Ты - настоящая Варвара в лучшем смысле этого слова: сильная, красивая и невероятно особенная!</p>
                        </div>
                        
                        <div class="meaning-photo" style="background-image: url('photos/meaning1.jpg')">
                            <div class="photo-caption">Настоящая Варвара</div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 8: Дом -->
        <section id="home" class="magazine-page">
            <div class="page-content">
                <div class="home-layout">
                    <div class="home-photo" style="background-image: url('photos/home1.jpg')"></div>
                    <div class="home-text">
                        <h2>ЖИТЬ НЕ ИЗ ТРЕВОГИ,</h2>
                        <h3>а из любви</h3>
                        <div class="home-quote">
                            <p>"Дом не там, где ты живешь, а там, где тебя ждут и любят таким, какой ты есть."</p>
                        </div>
                        <div class="home-message">
                            <p>Ты создаешь уют и тепло везде, где появляешься. С тобой любое место становится домом.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 9: Глаза -->
        <section id="eyes" class="magazine-page">
            <div class="page-content">
                <div class="eyes-layout">
                    <div class="eyes-photo" style="background-image: url('photos/eyes1.jpg')">
                        <div class="eyes-overlay"></div>
                    </div>
                    <div class="eyes-text">
                        <h2>О чём говорят твои глаза...</h2>
                        <div class="eyes-description">
                            <p>В твоих глазах - целая вселенная. Они меняют цвет в зависимости от настроения: то становятся глубокими, как океан, то светлыми, как небо после дождя.</p>
                            <p>Когда ты смотришь на человека, кажется, что видишь его душу. В твоём взгляде столько тепла, понимания и мудрости, что хочется рассказать всё-всё.</p>
                            <p>Это не просто глаза - это врата в прекрасный мир, который ты носишь в себе.</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 10: Поиск Google -->
        <section id="google" class="magazine-page">
            <div class="page-content">
                <div class="google-layout">
                    <div class="google-header">
                        <h1 class="google-logo">Google</h1>
                    </div>
                    
                    <div class="search-container">
                        <div class="search-box">
                            <div class="search-icon">🔍</div>
                            <div class="search-query">самая лучшая сестра</div>
                        </div>
                        <button class="search-btn">Поиск в Google</button>
                    </div>
                    
                    <div class="search-results">
                        <div class="result-item featured">
                            <div class="result-title">Варя - идеальная сестра ★★★★★</div>
                            <div class="result-url">www.family.best/sisters/varya</div>
                            <div class="result-desc">Найдена самая лучшая сестра на свете. Обладает сверхспособностями: забота, поддержка, бесконечная любовь.</div>
                        </div>
                        
                        <div class="result-item">
                            <div class="result-title">Почему Варя - лучшая сестра?</div>
                            <div class="result-url">www.sisterhood.perfect/varya</div>
                            <div class="result-desc">1001 причина почему эта девушка - настоящее сокровище для своей семьи.</div>
                        </div>
                        
                        <div class="photos-grid">
                            <div class="google-photo" style="background-image: url('photos/google1.jpg')"></div>
                            <div class="google-photo" style="background-image: url('photos/google2.jpg')"></div>
                            <div class="google-photo" style="background-image: url('photos/google3.jpg')"></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Страница 11: Характер -->
        <section id="character" class="magazine-page">
            <div class="page-content">
                <div class="character-layout">
                    <div class="character-header">
                        <h1>ХАРАКТЕР</h1>
                        <div class="character-subtitle">Уникальная личность</div>
                    </div>
                    
                    <div class="character-content">
                        <div class="character-photos">
                            <div class="character-photo main" style="background-image: url('photos/character1.jpg')"></div>
                            <div class="character-photo small" style="background-image: url('photos/character2.jpg')"></div>
                        </div>
                        
                        <div class="character-traits">
                            <div class="trait-category">
                                <h3>💖 Душевные качества</h3>
                                <ul>
                                    <li>Невероятно добрая и отзывчивая</li>
                                    <li>Всегда готова помочь</li>
                                    <li>Обладает прекрасным чувством юмора</li>
                                    <li>Искренняя и честная</li>
                                </ul>
                            </div>
                            
                            <div class="trait-category">
                                <h3>🌟 Таланты и способности</h3>
                                <ul>
                                    <li>Умеет слушать и понимать</li>
                                    <li>Создает уют вокруг себя</li>
                                    <li>Вдохновляет других</li>
                                    <li>Обладает творческим мышлением</li>
                                </ul>
                            </div>
                            
                            <div class="trait-category">
                                <h3>✨ Особенности</h3>
                                <ul>
                                    <li>Уникальное чувство стиля</li>
                                    <li>Прекрасный вкус</li>
                                    <li>Умение радоваться мелочам</li>
                                    <li>Невероятная сила духа</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                    
                    <div class="character-footer">
                        <div class="final-message">
                            <h2>С Днём Рождения, дорогая Варя! 🎂</h2>
                            <p>Ты - самое ценное сокровище нашей семьи! Любим тебя бесконечно! 💖</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- Навигационные стрелки -->
    <div class="page-nav">
        <button id="prevPage" class="nav-arrow">‹</button>
        <div class="page-indicator">
            <span id="currentPage">1</span> / <span id="totalPages">11</span>
        </div>
        <button id="nextPage" class="nav-arrow">›</button>
    </div>

    <!-- Кнопка вверх -->
    <button id="scrollToTop" class="scroll-top-btn">↑</button>

    <script src="script.js"></script>
    <!-- QR-код для быстрого доступа -->
<div id="qrcode-modal" class="qrcode-modal">
    <div class="qrcode-content">
        <span class="qrcode-close">&times;</span>
        <h3>Отсканируй для быстрого доступа 📱</h3>
        <div class="qrcode-image">
            <!-- Здесь будет твой QR-код -->
            <div class="qrcode-placeholder">
                <p>Добавь сюда свой QR-код</p>
                <p>↓</p>
            </div>
        </div>
        <p class="qrcode-text">Сохрани журнал на телефон</p>
        <button class="qrcode-btn" onclick="shareJournal()">Поделиться журналом</button>
    </div>
</div>

<button id="qrcode-btn" class="qrcode-floating-btn">📱 QR</button>
</body>
</html>
