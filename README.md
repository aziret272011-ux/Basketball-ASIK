# Basketball-ASIK
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>АЗИРЕТ - Баскетбол</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #0f172a;
            color: white;
        }

        header {
            background: linear-gradient(90deg, orange, red);
            padding: 25px;
            text-align: center;
            font-size: 32px;
            font-weight: bold;
        }

        nav {
            background: #1e293b;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        nav a:hover {
            color: orange;
        }

        section {
            padding: 30px;
        }

        h2 {
            color: orange;
        }

        .players {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
        }

        .card {
            background: #1e293b;
            border-radius: 15px;
            width: 220px;
            overflow: hidden;
            box-shadow: 0 0 10px rgba(0,0,0,0.5);
            transition: 0.3s;
        }

        .card:hover {
            transform: scale(1.05);
        }

        .card img {
            width: 100%;
            height: 220px;
            object-fit: cover;
        }

        .card-content {
            padding: 15px;
        }

        footer {
            background: #020617;
            text-align: center;
            padding: 15px;
            font-size: 14px;
            color: gray;
        }
    </style>
</head>
<body>

<header>
    АЗИРЕТ 🏀
</header>

<nav>
    <a href="#about">О баскетболе</a>
    <a href="#players">Игроки</a>
</nav>

<section id="about">
    <h2>Что такое баскетбол?</h2>
    <p>
        Баскетбол -- одна из тех редких игр, у которых есть точная дата рождения, имя «отца» и даже забавная предыстория. Это не просто спорт, а результат инженерной мысли преподавателя, которому нужно было чем-то занять буйных студентов зимой.
🏀 Рождение легенды: 1891 год
История началась в декабре 1891 года в Спрингфилдском колледже (Массачусетс, США). Молодой преподаватель физкультуры, канадец Джеймс Нейсмит, столкнулся с проблемой: на улице холодно, гимнастика студентам надоела, а их энергию нужно было куда-то девать.
    </p>
</section>

<section id="players">
    <h2>Легенды баскетбола</h2>

    <div class="players">

        <div class="card">
            <img src="<a href="https://ibb.co/yFcnzGY6"><img src="https://i.ibb.co/chScWMC6/63d22f6e02e8bd237227782b.jpg" alt="63d22f6e02e8bd237227782b" border="0"></a>">
            <div class="card-content">
                <h3>Стефен Карри</h3>
                <p>Стефен Карри -- человек, который буквально изменил современный баскетбол, сделав трёхочковые броски главным оружием в игре. Вот основные факты из его биографии и карьеры:</p>
            </div>
        </div>

        <div class="card">
            <img src="https://upload.wikimedia.org/wikipedia/commons/a/ae/Michael_Jordan_in_2014.jpg">
            <div class="card-content">
                <h3>Майкл Джордан</h3>
                <p>Майкл Джордан -- это не просто легенда баскетбола, это имя, ставшее синонимом стремления к совершенству. Его влияние выходит далеко за пределы паркета, охватывая мир моды, бизнеса и поп-культуры.</p>
            </div>
        </div>

        <div class="card">
            <img src="<a href="https://ibb.co/4RvdXYhq"><img src="https://i.ibb.co/Mkw6tGFv/17330582441175352615.jpg" alt="17330582441175352615" border="0"></a>">
            <div class="card-content">
                <h3>Леброн Джеймс</h3>
                <p>Леброн Джеймс -- один из величайших баскетболистов в истории, чья карьера охватывает более двух десятилетий на самом высоком уровне. Его часто сравнивают с Майклом Джорданом в спорах о титуле «величайшего всех времен» (GOAT).</p>
            </div>
        </div>

        <div class="card">
            <img src="https://upload.wikimedia.org/wikipedia/commons/5/56/Kobe_Bryant_2014.jpg">
            <div class="card-content">
                <h3>Коби Брайант</h3>
                <p>Коби Брайант (1978–2020) -- один из величайших баскетболистов в истории, который всю свою 20-летнюю карьеру в НБА (с 1996 по 2016 год) провел в составе одной команды -- «Лос-Анджелес Лейкерс». Его имя стало синонимом невероятного трудолюбия и воли к победе, известных как «Mamba Mentality» (Менталитет Мамбы).</p>
            </div>
        </div>

    </div>
</section>

<footer>
    © 2026 АЗИРЕТ | Баскетбольный сайт
</footer>

</body>
</html>
