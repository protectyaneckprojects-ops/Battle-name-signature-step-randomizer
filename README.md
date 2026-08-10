<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Protect ya'neck — BATTLE NAME & STEP GENERATOR</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
        }

        body {
            min-height: 100vh;
            background: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 1.5rem;
            position: relative;
            overflow-x: hidden;
        }

        .card {
            max-width: 680px;
            width: 100%;
            background: #ffffff;
            border: 2px solid #FF6B00;
            border-radius: 3rem;
            padding: 2.5rem 2rem;
            box-shadow: 0 0 40px rgba(255, 107, 0, 0.2);
            transition: 0.3s;
            position: relative;
            z-index: 2;
        }

        .title {
            font-size: 2.2rem;
            font-weight: 900;
            text-transform: uppercase;
            letter-spacing: 3px;
            color: #FF6B00;
            text-shadow: 0 0 12px rgba(255, 107, 0, 0.4);
            text-align: center;
            line-height: 1.2;
        }

        .subtitle {
            text-align: center;
            font-weight: 600;
            font-size: 1rem;
            letter-spacing: 2px;
            color: #000000;
            margin-top: 4px;
            border-top: 1px solid rgba(255, 107, 0, 0.3);
            padding-top: 10px;
        }

        .subtitle .ru {
            display: block;
            font-size: 0.7rem;
            color: #888888;
            font-weight: 400;
            letter-spacing: 0px;
            margin-top: 2px;
        }

        .form {
            margin-top: 2rem;
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .form label {
            font-weight: 600;
            color: #000000;
            font-size: 0.9rem;
            letter-spacing: 1px;
            display: flex;
            flex-direction: column;
            gap: 2px;
        }

        .form label .ru {
            font-weight: 400;
            color: #888888;
            font-size: 0.65rem;
            letter-spacing: 0px;
        }

        .form input, .form select {
            padding: 0.75rem 1.2rem;
            border-radius: 60px;
            border: 1px solid #cccccc;
            background: #f5f5f5;
            color: #000000;
            font-size: 1rem;
            font-weight: 500;
            transition: 0.2s;
            outline: none;
            margin-top: 2px;
        }

        .form input:focus, .form select:focus {
            border-color: #FF6B00;
            box-shadow: 0 0 16px rgba(255, 107, 0, 0.3);
            background: #ffffff;
        }

        .form input::placeholder {
            color: #888888;
            font-weight: 300;
        }

        .form select option {
            background: #ffffff;
            color: #000000;
        }

        .btn-row {
            display: flex;
            gap: 0.8rem;
            margin-top: 0.75rem;
            flex-wrap: wrap;
        }

        .btn {
            flex: 1;
            min-width: 140px;
            padding: 1rem 1.8rem;
            background: #FF6B00;
            border: none;
            border-radius: 60px;
            font-weight: 800;
            font-size: 1.1rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: #ffffff;
            cursor: pointer;
            transition: 0.25s;
            box-shadow: 0 0 24px rgba(255, 107, 0, 0.4);
            position: relative;
            z-index: 10;
            text-align: center;
        }

        .btn:hover {
            transform: scale(1.02);
            background: #FF7F2A;
            box-shadow: 0 0 48px rgba(255, 107, 0, 0.6);
        }

        .btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
            transform: none;
        }

        .btn-random {
            background: transparent;
            border: 2px solid #FF6B00;
            color: #FF6B00;
            box-shadow: none;
            flex: 0.6;
            min-width: 100px;
        }

        .btn-random:hover {
            background: rgba(255, 107, 0, 0.1);
            box-shadow: 0 0 32px rgba(255, 107, 0, 0.3);
        }

        .result {
            margin-top: 2.2rem;
            border-top: 2px dashed rgba(255, 107, 0, 0.3);
            padding-top: 1.8rem;
            display: none;
            flex-direction: column;
            gap: 1rem;
            position: relative;
            z-index: 5;
        }

        .result.show {
            display: flex;
        }

        .battle-card {
            background: #f5f5f5;
            border-radius: 2rem;
            padding: 1.5rem 1.2rem;
            border-left: 8px solid #FF6B00;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.08);
        }

        .battle-name {
            font-size: 2rem;
            font-weight: 900;
            color: #000000;
            text-shadow: 0 0 12px rgba(255, 107, 0, 0.2);
            letter-spacing: 1px;
            word-break: break-word;
        }

        .battle-name .ru {
            display: block;
            font-size: 0.65rem;
            color: #888888;
            font-weight: 400;
            letter-spacing: 0px;
            margin-top: 2px;
        }

        .battle-sub {
            font-size: 0.9rem;
            color: #333333;
            margin-top: 2px;
        }

        .battle-sub .ru {
            display: block;
            font-size: 0.65rem;
            color: #888888;
            font-weight: 400;
            margin-top: 1px;
        }

        .step-block {
            margin-top: 0.75rem;
            background: #ffffff;
            border-radius: 1.5rem;
            padding: 1.2rem 1.2rem;
            border: 1px solid rgba(255, 107, 0, 0.4);
        }

        .step-label {
            font-size: 0.7rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            color: #FF6B00;
            font-weight: 700;
        }

        .step-label .ru {
            display: block;
            font-size: 0.6rem;
            text-transform: none;
            letter-spacing: 0px;
            color: #888888;
            font-weight: 400;
            margin-top: 1px;
        }

        .step-main {
            font-size: 1.6rem;
            font-weight: 800;
            color: #000000;
            margin: 4px 0 2px;
            line-height: 1.2;
        }

        .step-desc {
            color: #333333;
            font-weight: 400;
            font-size: 1rem;
        }

        .step-desc .ru {
            display: block;
            font-size: 0.65rem;
            color: #888888;
            font-weight: 400;
            margin-top: 1px;
        }

        .footer-tag {
            margin-top: 0.8rem;
            font-size: 0.75rem;
            text-align: right;
            color: #888888;
            letter-spacing: 2px;
            border-top: 1px solid rgba(255, 107, 0, 0.2);
            padding-top: 10px;
        }

        .footer-tag span {
            color: #FF6B00;
            font-weight: 700;
        }

        .footer-tag .ru {
            display: block;
            font-size: 0.6rem;
            color: #aaaaaa;
            letter-spacing: 0px;
            font-weight: 400;
            margin-top: 1px;
        }

        .share-row {
            display: flex;
            gap: 0.8rem;
            margin-top: 0.5rem;
            flex-wrap: wrap;
        }

        .btn-share {
            flex: 1;
            min-width: 120px;
            padding: 0.8rem 1.2rem;
            background: transparent;
            border: 2px solid #FF6B00;
            border-radius: 60px;
            font-weight: 700;
            font-size: 0.95rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #FF6B00;
            cursor: pointer;
            transition: 0.3s;
            box-shadow: 0 0 16px rgba(255, 107, 0, 0.1);
            text-align: center;
        }

        .btn-share:hover {
            background: #FF6B00;
            color: #ffffff;
            box-shadow: 0 0 32px rgba(255, 107, 0, 0.4);
            transform: scale(1.02);
        }

        .btn-share.copied {
            border-color: #4caf50;
            color: #4caf50;
            box-shadow: 0 0 32px rgba(76, 175, 80, 0.4);
        }

        .btn-share.download {
            border-color: #FF6B00;
            color: #FF6B00;
        }

        .btn-share.download:hover {
            background: #FF6B00;
            color: #ffffff;
            box-shadow: 0 0 32px rgba(255, 107, 0, 0.4);
        }

        .katana-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 9999;
            opacity: 0;
            transition: opacity 0.15s;
        }

        .katana-overlay.active {
            opacity: 1;
            pointer-events: auto;
        }

        .slash-line {
            position: absolute;
            top: -10%;
            left: -10%;
            width: 140%;
            height: 140%;
            background: transparent;
            transform: rotate(-30deg) scale(0);
            transition: none;
        }

        .katana-overlay.active .slash-line {
            animation: slashAnim 0.9s cubic-bezier(0.25, 0.1, 0.15, 1) forwards;
        }

        @keyframes slashAnim {
            0% {
                transform: rotate(-30deg) scale(0);
                background: transparent;
                box-shadow: none;
            }
            15% {
                background: rgba(255, 107, 0, 0.1);
                box-shadow: 0 0 60px 20px rgba(255, 107, 0, 0.3);
            }
            40% {
                transform: rotate(-30deg) scale(1.2);
                background: rgba(255, 107, 0, 0.2);
                box-shadow: 0 0 120px 60px rgba(255, 107, 0, 0.5);
            }
            65% {
                transform: rotate(-30deg) scale(1.4);
                background: rgba(255, 107, 0, 0.1);
                box-shadow: 0 0 80px 40px rgba(255, 107, 0, 0.2);
            }
            100% {
                transform: rotate(-30deg) scale(1.5);
                background: transparent;
                box-shadow: 0 0 0px 0px rgba(255, 107, 0, 0);
            }
        }

        .slash-line::after {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            width: 4px;
            height: 200%;
            background: linear-gradient(180deg, transparent 0%, #FF6B00 20%, #FF9F4A 50%, #FF6B00 80%, transparent 100%);
            transform: translate(-50%, -50%) scaleY(0);
            border-radius: 4px;
            box-shadow: 0 0 40px 10px rgba(255, 107, 0, 0.6);
        }

        .katana-overlay.active .slash-line::after {
            animation: bladeSlice 0.8s cubic-bezier(0.25, 0.1, 0.15, 1) forwards;
        }

        @keyframes bladeSlice {
            0% {
                transform: translate(-50%, -50%) scaleY(0);
                opacity: 1;
            }
            30% {
                transform: translate(-50%, -50%) scaleY(1);
                opacity: 1;
            }
            70% {
                transform: translate(-50%, -50%) scaleY(1);
                opacity: 1;
            }
            100% {
                transform: translate(-50%, -50%) scaleY(0);
                opacity: 0;
            }
        }

        .flash {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle, #FF6B00, transparent 70%);
            opacity: 0;
            pointer-events: none;
            z-index: 9998;
            transition: opacity 0.1s;
        }

        .flash.active {
            animation: flashBang 0.6s ease-out forwards;
        }

        @keyframes flashBang {
            0% {
                opacity: 0.8;
                transform: scale(0.8);
            }
            40% {
                opacity: 0.6;
                transform: scale(1.2);
            }
            100% {
                opacity: 0;
                transform: scale(1.5);
            }
        }

        @media (max-width: 480px) {
            .card { padding: 1.8rem 1.2rem; }
            .title { font-size: 1.6rem; }
            .battle-name { font-size: 1.5rem; }
            .step-main { font-size: 1.3rem; }
            .share-row { flex-direction: column; }
            .btn-share { min-width: auto; }
            .btn-row { flex-direction: column; }
            .btn { min-width: auto; }
            .btn-random { flex: 1; }
        }
    </style>
</head>
<body>

<div class="katana-overlay" id="katanaOverlay">
    <div class="slash-line"></div>
</div>
<div class="flash" id="flash"></div>

<div class="card">
    <div class="title">Protect ya'neck</div>
    <div class="subtitle">
        ⚔ BATTLE NAME &amp; BASIC STEP GENERATOR ⚔
        <span class="ru">Генератор баттл-имени и базового степа</span>
    </div>

    <form class="form" id="form">
        <label>
            First Name
            <span class="ru">Имя</span>
            <input type="text" id="firstName" placeholder="e.g. Anna" />
        </label>
        <label>
            Last Name
            <span class="ru">Фамилия</span>
            <input type="text" id="lastName" placeholder="e.g. Panfilova" />
        </label>
        <label>
            City (optional)
            <span class="ru">Город (опционально)</span>
            <input type="text" id="city" placeholder="e.g. Moscow, Brooklyn, Tokyo" />
        </label>
        <label>
            Gender
            <span class="ru">Пол</span>
            <select id="gender">
                <option value="female">Female</option>
                <option value="male">Male</option>
                <option value="other">Other</option>
            </select>
        </label>
        <label>
            Birth Date
            <span class="ru">Дата рождения</span>
            <input type="date" id="birthdate" />
        </label>
        
        <div class="btn-row">
            <button type="submit" class="btn" id="generateBtn">⚡ Generate</button>
            <button type="button" class="btn btn-random" id="randomBtn">🎲 Random</button>
        </div>
    </form>

    <div class="result" id="resultBox">
        <div id="cardForExport">
            <div class="battle-card">
                <div class="battle-name" id="battleName">Banana Viper</div>
                <div class="battle-sub" id="battleSub"></div>
            </div>
            <div class="step-block">
                <div class="step-label">
                    🔥 signature basic step
                    <span class="ru">коронный базовый степ</span>
                </div>
                <div class="step-main" id="stepMain">Superman (crank dat)</div>
                <div class="step-desc" id="stepDesc"></div>
            </div>
            <div class="footer-tag">
                🎤 <span id="tagline">born to groove</span>
                <span class="ru">рождён(а) грувить</span>
            </div>
        </div>

        <div class="share-row">
            <button class="btn-share" id="shareBtn">📋 Share</button>
            <button class="btn-share download" id="downloadBtn">💾 Download PNG</button>
        </div>
    </div>
</div>

<script>
    (function() {
        // ===== DICTIONARIES =====
        const traits = [
            'Strong', 'Cocky', 'Fast', 'Bold', 'Flexible',
            'Powerful', 'Sharp', 'Smooth', 'Hard', 'Wild',
            'Stylish', 'Sly', 'Fierce', 'Dynamic', 'Graceful',
            'Explosive', 'Cold', 'Fiery', 'Shadow', 'Steel',
            'Unstoppable', 'Precise', 'Lightning', 'Groovy', 'Chill'
        ];

        const neutralPrefixes = ['Lil', 'Big', 'Young', 'Old', 'Kid', 'Fresh', 'Funky', 'Crazy', 'Soul', 'Real', 'Original', 'Dope', 'Smooth', 'Chill', 'Fly', 'Ill', 'Supa', 'Ultra', 'Raw', 'Ruthless', 'Savage'];
        const femalePrefixes = ['Lady', 'Queen', 'Princess', 'Sista', 'Goddess', 'Diva'];
        const malePrefixes = ['Sir', 'King', 'Prince', 'Bro', 'G', 'Boss'];
        
        const tags = ['Flow', 'Beat', 'Breaker', 'Rock', 'Flex', 'Wave', 'Step', 'Move', 'Ghost', 'Phantom', 'Shadow', 'Storm', 'Zero', 'K.O.', 'X', 'Z', 'One', 'Man', 'Boy', 'Girl', 'Star', 'King', 'Queen', 'Beast', 'Monster', 'Legend', 'Vibe', 'Swag', 'Juice', 'Drip', 'Sauce', 'Fresh', 'Dope', 'Smooth', 'Chill', 'Funk', 'Soul', 'Groove', 'Poppin', 'Lockin', 'Rockin', 'Bouncin', 'Skatin', 'Woppin', 'Jerk', 'Smurf', 'Prep', 'Outlaw', 'Pope', 'Dap', 'Loonel'];
        
        const food = ['Taco', 'Burger', 'Pizza', 'Sushi', 'Ramen', 'Bacon', 'Waffle', 'Muffin', 'Cookie', 'Donut', 'Cheese', 'Chili', 'Pepper', 'Salt', 'Sugar', 'Honey', 'Milk', 'Candy', 'Pancake', 'Toast', 'Avocado', 'BubbleTea', 'Kimchi', 'Wasabi', 'Nacho', 'Gumbo', 'Jambalaya', 'Popcorn', 'Banana'];
        const animals = ['Wolf', 'Fox', 'Tiger', 'Lion', 'Bear', 'Shark', 'Eagle', 'Hawk', 'Falcon', 'Viper', 'Cobra', 'Panther', 'Leopard', 'Cheetah', 'Rhino', 'Buffalo', 'Panda', 'Koala', 'Dragon', 'Phoenix', 'Unicorn', 'Raven', 'Scorpion', 'Spider'];
        const heroes = ['Goku', 'Naruto', 'Luffy', 'Ichigo', 'Saitama', 'Eren', 'Levi', 'Gojo', 'Itachi', 'Kakashi', 'Gundam', 'Optimus', 'Bumblebee', 'Groot', 'Rocket', 'Thor', 'Loki', 'Spider', 'Bat', 'Joker', 'Harley', 'Venom', 'Deadpool', 'Wolverine', 'Mario', 'Sonic', 'Pikachu', 'Charizard', 'Mewtwo', 'Simpson', 'Robocop', 'Alf', 'SpongeBob', 'JamesBrown', 'Jackson', 'Bizmarkie', 'WuTang', 'HeavyD', 'RobBase', 'FatherMC', 'KidAndPlay', 'Humpty'];

        const moves = [
            'Steve Martin', 'Roger Rabbit', 'Runnin Men', 'Reebok', 'Patty Duke', 'Robocop', 'Filla', 'Criss Cross', 'Sponj Bob', 'Bart Simpson',
            'Janet Jackson', 'Jigolo', 'smurf', 'skate', 'whop', 'James Brown', 'jerk', 'funky pinguin', 'loose booty', 'Alf',
            'Atl Stomp', 'Bizmarkie', 'beneton', 'Golf', 'Basketball', 'Beneton', 'Al-Bee (Jamaican)', 'Tone Wop', 'Harlem Shake', 'Bank Heard Bounce',
            'Outlaw', 'pope', 'dap', 'loonel', 'cabbage patch', 'prep', 'guess', 'cross over (like basketball)', 'tost is up', 'James Brown',
            'jack in da box', 'charlston', 'wu-tung-clan', 'the heavy D', 'the bump', 'remember the time (like bart simpson)', 'mashed potatoe', 'rob base', 'alfa', 'heeltoe',
            'uptown', 'red law', 'pop, lock & drop it', 'aunt jackie', 'lean back', 'shoulders lean', 'chicken needle soup', 'superman (crank dat)', 'wreck\'n\'shop', 'tlc/what about friends',
            'gigolo', 'gucci guess', 'bounce rock skate', 'camel walk', 'the slide', 'trammps', 'push-and-pull', 'ATL Walk', 'ATL Slide', 'LL Bom',
            'Father MC', 'Perculator', 'Kid and play', 'entipide', 'Humpty dance', 'the butt', 'every little step', 'Hummer time', 'rythm nation', 'moon walker',
            'big girl', 'scotland yard', 'the wave'
        ];

        // ===== CITIES =====
        const cityVibes = {
            'Москва': ['powerful', 'cold', 'sharp'],
            'Санкт-Петербург': ['smooth', 'stylish', 'cold'],
            'Нижний Новгород': ['raw', 'powerful', 'bold'],
            'Казань': ['precise', 'fast', 'stylish'],
            'Екатеринбург': ['hard', 'cold', 'powerful'],
            'Новосибирск': ['cold', 'sharp', 'fast'],
            'Сочи': ['explosive', 'wild', 'groovy'],
            'Краснодар': ['smooth', 'groovy', 'chill'],
            'Владивосток': ['wild', 'cold', 'sharp'],
            'Ростов-на-Дону': ['raw', 'bold', 'funky'],
            'Красноярск': ['cold', 'hard', 'powerful'],
            'Уфа': ['precise', 'sharp', 'smooth'],
            'Воронеж': ['groovy', 'soulful', 'chill'],
            'Пермь': ['hard', 'cold', 'raw'],
            'Волгоград': ['powerful', 'bold', 'hard'],
            'Саратов': ['smooth', 'groovy', 'chill'],
            'Тюмень': ['fast', 'sharp', 'precise'],
            'Иркутск': ['cold', 'wild', 'raw'],
            'Ярославль': ['soulful', 'smooth', 'chill'],
            'Махачкала': ['explosive', 'wild', 'fiery'],
            'Омск': ['cold', 'hard', 'raw'],
            'Самара': ['groovy', 'smooth', 'chill'],
            'Калининград': ['smooth', 'chill', 'stylish'],
            'Мурманск': ['cold', 'hard', 'sharp'],
            'Хабаровск': ['sharp', 'wild', 'cold'],
            'Архангельск': ['cold', 'hard', 'raw'],
            'Владимир': ['smooth', 'soulful', 'chill'],
            'Вологда': ['soulful', 'smooth', 'chill'],
            'Воркута': ['cold', 'hard', 'raw'],
            'Грозный': ['explosive', 'fierce', 'bold'],
            'Иваново': ['smooth', 'soulful', 'chill'],
            'Ижевск': ['hard', 'precise', 'cold'],
            'Кемерово': ['hard', 'raw', 'cold'],
            'Киров': ['soulful', 'smooth', 'chill'],
            'Кострома': ['soulful', 'smooth', 'chill'],
            'Курск': ['powerful', 'bold', 'hard'],
            'Липецк': ['smooth', 'groovy', 'chill'],
            'Магнитогорск': ['hard', 'powerful', 'cold'],
            'Набережные Челны': ['precise', 'fast', 'hard'],
            'Нижний Тагил': ['hard', 'raw', 'cold'],
            'Новокузнецк': ['cold', 'hard', 'raw'],
            'Оренбург': ['smooth', 'groovy', 'chill'],
            'Пенза': ['soulful', 'smooth', 'chill'],
            'Псков': ['cold', 'smooth', 'soulful'],
            'Рязань': ['bold', 'raw', 'powerful'],
            'Смоленск': ['soulful', 'cold', 'smooth'],
            'Тамбов': ['soulful', 'smooth', 'chill'],
            'Тверь': ['smooth', 'soulful', 'chill'],
            'Томск': ['cold', 'sharp', 'precise'],
            'Тула': ['hard', 'precise', 'bold'],
            'Улан-Удэ': ['wild', 'cold', 'raw'],
            'Ульяновск': ['smooth', 'groovy', 'chill'],
            'Чебоксары': ['smooth', 'soulful', 'chill'],
            'Челябинск': ['hard', 'powerful', 'cold'],
            'Чита': ['cold', 'wild', 'raw'],
            'Южно-Сахалинск': ['cold', 'sharp', 'wild'],
            'Якутск': ['cold', 'hard', 'raw'],
            'Сургут': ['cold', 'hard', 'raw'],
            'Брянск': ['soulful', 'smooth', 'chill'],
            'Белгород': ['soulful', 'smooth', 'chill'],
            'Владикавказ': ['explosive', 'wild', 'fierce'],
            'Нальчик': ['smooth', 'groovy', 'chill'],
            'Петрозаводск': ['cold', 'smooth', 'soulful'],
            'Северодвинск': ['cold', 'hard', 'raw'],
            'Киев': ['powerful', 'stylish', 'soulful'],
            'Харьков': ['hard', 'precise', 'bold'],
            'Одесса': ['smooth', 'groovy', 'chill'],
            'Днепр': ['raw', 'powerful', 'fast'],
            'Львов': ['smooth', 'stylish', 'chill'],
            'Запорожье': ['hard', 'powerful', 'raw'],
            'Минск': ['cold', 'precise', 'smooth'],
            'Гомель': ['soulful', 'smooth', 'chill'],
            'Могилёв': ['hard', 'cold', 'raw'],
            'Витебск': ['smooth', 'soulful', 'chill'],
            'Алматы': ['smooth', 'stylish', 'groovy'],
            'Астана': ['cold', 'powerful', 'precise'],
            'Шымкент': ['explosive', 'wild', 'groovy'],
            'Караганда': ['hard', 'cold', 'raw'],
            'Атырау': ['smooth', 'groovy', 'chill'],
            'Ташкент': ['fast', 'precise', 'stylish'],
            'Самарканд': ['smooth', 'soulful', 'chill'],
            'Бухара': ['soulful', 'smooth', 'chill'],
            'Баку': ['powerful', 'hot', 'stylish'],
            'Гянджа': ['smooth', 'groovy', 'chill'],
            'Тбилиси': ['explosive', 'stylish', 'groovy'],
            'Кутаиси': ['smooth', 'soulful', 'chill'],
            'Ереван': ['powerful', 'stylish', 'soulful'],
            'Гюмри': ['cold', 'hard', 'raw'],
            'Кишинёв': ['smooth', 'groovy', 'chill'],
            'Тирасполь': ['cold', 'hard', 'raw'],
            'Рига': ['cold', 'smooth', 'stylish'],
            'Вильнюс': ['smooth', 'stylish', 'chill'],
            'Таллин': ['cold', 'precise', 'smooth'],
            'Brooklyn': ['bold', 'aggressive', 'raw'],
            'Bronx': ['aggressive', 'hard', 'raw'],
            'LA': ['chill', 'smooth', 'groovy'],
            'Chicago': ['raw', 'powerful', 'bold'],
            'Atlanta': ['funky', 'soulful', 'groovy'],
            'Detroit': ['hard', 'raw', 'soulful'],
            'Miami': ['hot', 'explosive', 'groovy'],
            'Tokyo': ['precise', 'fast', 'sharp'],
            'Seoul': ['fast', 'precise', 'stylish'],
            'Shanghai': ['fast', 'sharp', 'precise'],
            'Mumbai': ['explosive', 'wild', 'groovy'],
            'Bangkok': ['smooth', 'wild', 'groovy'],
            'Singapore': ['precise', 'smooth', 'chill'],
            'London': ['sharp', 'cold', 'smooth'],
            'Paris': ['smooth', 'stylish', 'graceful'],
            'Berlin': ['hard', 'precise', 'cold'],
            'Amsterdam': ['chill', 'smooth', 'free'],
            'Barcelona': ['explosive', 'groovy', 'hot'],
            'Prague': ['smooth', 'stylish', 'cold'],
            'Vienna': ['precise', 'smooth', 'stylish'],
            'Stockholm': ['cold', 'sharp', 'smooth'],
            'Lisbon': ['smooth', 'groovy', 'chill'],
            'Rio': ['explosive', 'wild', 'fiery'],
            'Mexico City': ['raw', 'explosive', 'bold'],
            'Buenos Aires': ['smooth', 'groovy', 'stylish'],
            'Bogota': ['cold', 'sharp', 'groovy'],
            'CapeTown': ['wild', 'powerful', 'dynamic'],
            'Lagos': ['explosive', 'groovy', 'raw'],
            'Cairo': ['powerful', 'bold', 'smooth'],
            'Sydney': ['smooth', 'chill', 'groovy'],
            'Auckland': ['wild', 'smooth', 'chill']
        };

        const cityNames = Object.keys(cityVibes);

        function randomCity() {
            return cityNames[Math.floor(Math.random() * cityNames.length)];
        }

        function getCityVibes(city) {
            if (city && cityVibes[city]) {
                return cityVibes[city];
            }
            const defaultTraits = ['bold', 'aggressive', 'precise', 'sharp', 'smooth', 'cold', 'hard', 'explosive', 'chill', 'raw', 'funky', 'groovy', 'fast', 'wild'];
            return [defaultTraits[Math.floor(Math.random() * defaultTraits.length)]];
        }

        // ===== HELPERS =====
        function random(arr) { return arr[Math.floor(Math.random() * arr.length)]; }
        function capitalize(s) { if (!s) return ''; return s.charAt(0).toUpperCase() + s.slice(1).toLowerCase(); }
        function getMove(day, month) {
            const index = ((day - 1) + (month - 1) * 3) % moves.length;
            return moves[index];
        }
        function getTempo(year) {
            if (year % 5 === 0) return 'slow/chill tempo';
            if (year % 2 === 0) return 'fast tempo';
            return 'medium/groovy tempo';
        }
        function randomDate() {
            const year = 1965 + Math.floor(Math.random() * 40);
            const month = 1 + Math.floor(Math.random() * 12);
            const day = 1 + Math.floor(Math.random() * 28);
            return `${year}-${String(month).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
        }

        // ===== ZODIAC → EMOTION =====
        function getZodiac(month, day) {
            const dates = [
                { sign: 'Capricorn', start: { month: 1, day: 1 } },
                { sign: 'Aquarius', start: { month: 1, day: 20 } },
                { sign: 'Pisces', start: { month: 2, day: 19 } },
                { sign: 'Aries', start: { month: 3, day: 21 } },
                { sign: 'Taurus', start: { month: 4, day: 20 } },
                { sign: 'Gemini', start: { month: 5, day: 21 } },
                { sign: 'Cancer', start: { month: 6, day: 21 } },
                { sign: 'Leo', start: { month: 7, day: 23 } },
                { sign: 'Virgo', start: { month: 8, day: 23 } },
                { sign: 'Libra', start: { month: 9, day: 23 } },
                { sign: 'Scorpio', start: { month: 10, day: 23 } },
                { sign: 'Sagittarius', start: { month: 11, day: 22 } },
                { sign: 'Capricorn', start: { month: 12, day: 22 } }
            ];
            let zodiac = 'Aries';
            for (let i = dates.length - 1; i >= 0; i--) {
                if (month > dates[i].start.month || 
                    (month === dates[i].start.month && day >= dates[i].start.day)) {
                    zodiac = dates[i].sign;
                    break;
                }
            }
            return zodiac;
        }

        const zodiacEmotions = {
            'Aries': 'aggressive',
            'Taurus': 'powerful',
            'Gemini': 'playful',
            'Cancer': 'soulful',
            'Leo': 'royal',
            'Virgo': 'precise',
            'Libra': 'chill',
            'Scorpio': 'fierce',
            'Sagittarius': 'explosive',
            'Capricorn': 'cold',
            'Aquarius': 'funky',
            'Pisces': 'smooth-evil'
        };

        function getEmotion(month, day) {
            const zodiac = getZodiac(month, day);
            return zodiacEmotions[zodiac];
        }

        // ===== NAME TRANSFORM =====
        function transformName(name) {
            if (!name) return '';
            const n = name.toLowerCase();
            const len = n.length;
            const variants = [];
            variants.push(n.charAt(0).toUpperCase() + '.');
            if (len >= 2) variants.push(n.substring(0, 2).toUpperCase());
            if (len >= 3) variants.push(n.substring(0, 3).toUpperCase());
            if (len >= 3) variants.push(n.charAt(0).toUpperCase() + n.charAt(len - 1).toUpperCase());
            variants.push(n.charAt(0).toUpperCase());
            if (len >= 3) variants.push(n.split('').reverse().join('').substring(0, 3).toUpperCase());
            let xName = n;
            ['a','e','i','o','u','y'].forEach(v => xName = xName.replaceAll(v, 'x'));
            variants.push(xName.substring(0, Math.min(4, xName.length)).toUpperCase());
            let cons = n.replace(/[aeiouy]/g, '');
            if (cons.length >= 2) variants.push(cons.substring(0, 3).toUpperCase());
            if (len >= 5) {
                const mid = Math.floor(len / 2);
                variants.push(n.substring(mid - 1, mid + 2).toUpperCase());
            }
            if (len >= 2) variants.push(n.substring(0, 2).toUpperCase() + 'Z');
            if (len >= 2) variants.push(n.substring(0, 2).toUpperCase() + 'X');
            const unique = [...new Set(variants)];
            return unique[Math.floor(Math.random() * unique.length)];
        }

        // ===== PREFIXES BY GENDER =====
        function getPrefixes(gender) {
            const all = [...neutralPrefixes];
            if (gender === 'female') {
                return [...all, ...femalePrefixes];
            } else if (gender === 'male') {
                return [...all, ...malePrefixes];
            } else {
                return [...all, ...femalePrefixes, ...malePrefixes];
            }
        }

        // ===== BATTLE NAME GENERATOR =====
        let generationCounter = 0;
        let history = [];

        function addToHistory(name) {
            history.push(name);
            if (history.length > 10) {
                history.shift();
            }
        }

        function isInHistory(name) {
            return history.includes(name);
        }

        function generateBattleName(firstName, lastName, city, gender) {
            generationCounter++;
            
            const f = capitalize(firstName);
            const l = capitalize(lastName);
            const nameTransform = transformName(f);
            const prefixes = getPrefixes(gender);
            
            const finalCity = (city && city.trim() !== '') ? city : randomCity();
            const cityTraits = getCityVibes(finalCity);
            
            const shift = generationCounter % 7;
            const shuffledTraits = [...cityTraits, ...traits];
            const rotatedTraits = [
                ...shuffledTraits.slice(shift),
                ...shuffledTraits.slice(0, shift)
            ];
            
            const comboIndex = generationCounter % 6;
            let parts = [];
            
            switch(comboIndex) {
                case 0:
                    parts.push(`${random(rotatedTraits)} ${random(prefixes)} ${random([...food, ...animals])} ${random(tags)}`);
                    parts.push(`${random(rotatedTraits)} ${random(prefixes)} ${nameTransform} ${random(heroes)}`);
                    break;
                case 1:
                    parts.push(`${random(prefixes)} ${random(rotatedTraits)} ${random([...food, ...animals])}`);
                    parts.push(`${random(rotatedTraits)} ${nameTransform} ${random(tags)}`);
                    break;
                case 2:
                    parts.push(`${random(rotatedTraits)} ${random([...food, ...animals])} ${random(tags)}`);
                    parts.push(`${random(prefixes)} ${random(rotatedTraits)} ${nameTransform}`);
                    break;
                case 3:
                    parts.push(`${nameTransform} ${random(rotatedTraits)} ${random(tags)}`);
                    parts.push(`${random(rotatedTraits)} ${random(prefixes)} ${random([...food, ...animals])}`);
                    break;
                case 4:
                    parts.push(`${random(prefixes)} ${nameTransform} ${random(rotatedTraits)}`);
                    parts.push(`${random([...food, ...animals])} ${random(rotatedTraits)} ${random(tags)}`);
                    break;
                case 5:
                    parts.push(`${random(rotatedTraits)} ${random(tags)} ${nameTransform}`);
                    parts.push(`${random(prefixes)} ${random([...food, ...animals])} ${random(rotatedTraits)}`);
                    break;
                default:
                    parts.push(`${random(rotatedTraits)} ${random(prefixes)} ${random([...food, ...animals])} ${random(tags)}`);
                    parts.push(`${random(rotatedTraits)} ${nameTransform} ${random(tags)}`);
            }
            
            parts.push(`${random(rotatedTraits)} ${random(prefixes)} ${random([...food, ...animals])}`);
            parts.push(`${nameTransform} ${random(rotatedTraits)} ${random(tags)}`);
            
            let name;
            let attempts = 0;
            do {
                const finalIndex = (generationCounter + Math.floor(Math.random() * 3)) % parts.length;
                name = parts[finalIndex];
                attempts++;
                if (attempts > 10) break;
            } while (isInHistory(name));
            
            addToHistory(name);
            return name;
        }

        // ===== BATTLE CARD GENERATOR =====
        function generateTagline(month) {
            const lines = [
                'born to groove', 'hits the rhythm where it\'s quiet',
                'made of fire and funk', 'moves like a beast',
                'breaks the beat to dust', 'style is a strike',
                'dances like she breathes', 'queen of the battle floor',
                'every step is a shot', 'born for battles',
                'rhythm of the streets in her veins', 'she is movement'
            ];
            return lines[(month - 1) % lines.length];
        }

        function generateBattleCard(firstName, lastName, city, gender, birthdate) {
            const date = new Date(birthdate);
            const day = date.getDate();
            const month = date.getMonth() + 1;
            const year = date.getFullYear();
            return {
                name: generateBattleName(firstName, lastName, city, gender),
                step: getMove(day, month),
                desc: `${getEmotion(month, day)} · ${getTempo(year)}`,
                tagline: generateTagline(month)
            };
        }

        // ===== RANDOM GENERATOR =====
        function generateRandomCard() {
            const firstNames = ['Anna', 'Max', 'Leo', 'Mia', 'Noah', 'Liam', 'Emma', 'Olivia', 'Ava', 'Ethan', 'Lucas', 'Mason', 'Logan', 'Oliver', 'Elijah', 'James', 'Benjamin', 'Alexander', 'Charlotte', 'Sophia'];
            const lastNames = ['Panfilova', 'Smith', 'Johnson', 'Williams', 'Brown', 'Jones', 'Garcia', 'Miller', 'Davis', 'Rodriguez', 'Martinez', 'Hernandez', 'Lopez', 'Wilson', 'Anderson', 'Thomas', 'Taylor', 'Moore', 'Jackson', 'Martin', 'Lee', 'Perez', 'Thompson', 'White', 'Harris'];
            const firstName = random(firstNames);
            const lastName = random(lastNames);
            const city = randomCity();
            const gender = random(['female', 'male', 'other']);
            const birthdate = randomDate();
            return { firstName, lastName, city, gender, birthdate };
        }

        // ===== KATANA =====
        function playKatanaSound() {
            try {
                const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                const now = audioCtx.currentTime;
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(800, now);
                osc.frequency.exponentialRampToValueAtTime(2000, now + 0.15);
                osc.frequency.exponentialRampToValueAtTime(400, now + 0.3);
                gain.gain.setValueAtTime(0.08, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.3);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(now);
                osc.stop(now + 0.3);
                const osc2 = audioCtx.createOscillator();
                const gain2 = audioCtx.createGain();
                osc2.type = 'square';
                osc2.frequency.setValueAtTime(150, now + 0.1);
                osc2.frequency.exponentialRampToValueAtTime(50, now + 0.25);
                gain2.gain.setValueAtTime(0.15, now + 0.1);
                gain2.gain.exponentialRampToValueAtTime(0.001, now + 0.25);
                osc2.connect(gain2);
                gain2.connect(audioCtx.destination);
                osc2.start(now + 0.1);
                osc2.stop(now + 0.25);
                const bufferSize = audioCtx.sampleRate * 0.15;
                const buffer = audioCtx.createBuffer(1, bufferSize, audioCtx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    data[i] = (Math.random() * 2 - 1) * Math.exp(-i / bufferSize * 5);
                }
                const noise = audioCtx.createBufferSource();
                noise.buffer = buffer;
                const gain3 = audioCtx.createGain();
                gain3.gain.setValueAtTime(0.2, now + 0.05);
                gain3.gain.exponentialRampToValueAtTime(0.001, now + 0.2);
                noise.connect(gain3);
                gain3.connect(audioCtx.destination);
                noise.start(now + 0.05);
                noise.stop(now + 0.2);
            } catch(e) {}
        }

        const katanaOverlay = document.getElementById('katanaOverlay');
        const flash = document.getElementById('flash');

        function triggerKatana() {
            return new Promise((resolve) => {
                playKatanaSound();
                katanaOverlay.classList.remove('active');
                flash.classList.remove('active');
                void katanaOverlay.offsetWidth;
                katanaOverlay.classList.add('active');
                setTimeout(() => { flash.classList.add('active'); }, 400);
                setTimeout(() => {
                    katanaOverlay.classList.remove('active');
                    flash.classList.remove('active');
                    resolve();
                }, 1200);
            });
        }

        // ===== TRANSLATIONS =====
        // Переводы для слов в никнейме
        const nameTranslations = {
            'Strong': 'Сильный', 'Cocky': 'Наглый', 'Fast': 'Быстрый', 'Bold': 'Дерзкий', 'Flexible': 'Гибкий',
            'Powerful': 'Мощный', 'Sharp': 'Резкий', 'Smooth': 'Плавный', 'Hard': 'Жёсткий', 'Wild': 'Дикий',
            'Stylish': 'Стильный', 'Sly': 'Хитрый', 'Fierce': 'Свирепый', 'Dynamic': 'Динамичный', 'Graceful': 'Грациозный',
            'Explosive': 'Взрывной', 'Cold': 'Холодный', 'Fiery': 'Огненный', 'Shadow': 'Теневой', 'Steel': 'Стальной',
            'Unstoppable': 'Неудержимый', 'Precise': 'Точный', 'Lightning': 'Молниеносный', 'Groovy': 'Грувовый', 'Chill': 'Чилловый',
            'Lil': 'Малой', 'Big': 'Большой', 'Young': 'Молодой', 'Old': 'Старый', 'Kid': 'Кид',
            'Fresh': 'Свежий', 'Funky': 'Фанковый', 'Crazy': 'Безумный', 'Soul': 'Соул', 'Real': 'Настоящий',
            'Original': 'Оригинальный', 'Dope': 'Крутой', 'Fly': 'Стильный', 'Ill': 'Крутой', 'Supa': 'Супер',
            'Ultra': 'Ультра', 'Raw': 'Сырой', 'Ruthless': 'Беспощадный', 'Savage': 'Дикий',
            'Lady': 'Леди', 'Queen': 'Королева', 'Princess': 'Принцесса', 'Sista': 'Систа', 'Goddess': 'Богиня',
            'Diva': 'Дива', 'Sir': 'Сэр', 'King': 'Король', 'Prince': 'Принц', 'Bro': 'Бро', 'G': 'Джи', 'Boss': 'Босс',
            'Taco': 'Тако', 'Burger': 'Бургер', 'Pizza': 'Пицца', 'Sushi': 'Суши', 'Ramen': 'Рамен',
            'Bacon': 'Бекон', 'Waffle': 'Вафля', 'Muffin': 'Маффин', 'Cookie': 'Печенье', 'Donut': 'Пончик',
            'Cheese': 'Сыр', 'Chili': 'Чили', 'Pepper': 'Перец', 'Salt': 'Соль', 'Sugar': 'Сахар',
            'Honey': 'Мёд', 'Milk': 'Молоко', 'Candy': 'Конфета', 'Pancake': 'Блин', 'Toast': 'Тост',
            'Avocado': 'Авокадо', 'BubbleTea': 'Бабл-ти', 'Kimchi': 'Кимчи', 'Wasabi': 'Васаби', 'Nacho': 'Начо',
            'Gumbo': 'Гамбо', 'Jambalaya': 'Джамбалайя', 'Popcorn': 'Попкорн', 'Banana': 'Банан',
            'Wolf': 'Волк', 'Fox': 'Лиса', 'Tiger': 'Тигр', 'Lion': 'Лев', 'Bear': 'Медведь',
            'Shark': 'Акула', 'Eagle': 'Орёл', 'Hawk': 'Ястреб', 'Falcon': 'Сокол', 'Viper': 'Гадюка',
            'Cobra': 'Кобра', 'Panther': 'Пантера', 'Leopard': 'Леопард', 'Cheetah': 'Гепард', 'Rhino': 'Носорог',
            'Buffalo': 'Буйвол', 'Panda': 'Панда', 'Koala': 'Коала', 'Dragon': 'Дракон', 'Phoenix': 'Феникс',
            'Unicorn': 'Единорог', 'Raven': 'Ворон', 'Scorpion': 'Скорпион', 'Spider': 'Паук',
            'Flow': 'Поток', 'Beat': 'Бит', 'Breaker': 'Брейкер', 'Rock': 'Рок', 'Flex': 'Флекс',
            'Wave': 'Волна', 'Step': 'Шаг', 'Move': 'Движение', 'Ghost': 'Призрак', 'Phantom': 'Фантом',
            'Storm': 'Шторм', 'Zero': 'Ноль', 'K.O.': 'Нокаут', 'X': 'Икс', 'Z': 'Зет',
            'One': 'Один', 'Man': 'Человек', 'Boy': 'Парень', 'Girl': 'Девушка', 'Star': 'Звезда',
            'Beast': 'Зверь', 'Monster': 'Монстр', 'Legend': 'Легенда', 'Vibe': 'Вайб', 'Swag': 'Свэг',
            'Juice': 'Сок', 'Drip': 'Дрип', 'Sauce': 'Соус', 'Funk': 'Фанк', 'Groove': 'Грув',
            'Poppin': 'Поппинг', 'Lockin': 'Локинг', 'Rockin': 'Рокинг', 'Bouncin': 'Баунсинг',
            'Skatin': 'Скатинг', 'Woppin': 'Воппинг', 'Jerk': 'Джёрк', 'Smurf': 'Смерф', 'Prep': 'Преп',
            'Outlaw': 'Вне закона', 'Pope': 'Папа', 'Dap': 'Дэп', 'Loonel': 'Лунель'
        };

        function translateName(name) {
            if (!name) return name;
            const words = name.split(' ');
            const translated = words.map(word => {
                const clean = word.replace(/[^a-zA-Z]/g, '');
                if (nameTranslations[clean]) {
                    return word.replace(clean, nameTranslations[clean]);
                }
                return word;
            });
            return translated.join(' ');
        }

        // Переводы для подписей
        const translations = {
            'born to groove': 'рождён(а) грувить',
            'hits the rhythm where it\'s quiet': 'бьёт ритм там, где тишина',
            'made of fire and funk': 'сделана из огня и фанка',
            'moves like a beast': 'движется как зверь',
            'breaks the beat to dust': 'ломает бит в пыль',
            'style is a strike': 'её стиль — это удар',
            'dances like she breathes': 'танцует так, как дышит',
            'queen of the battle floor': 'королева баттл-пола',
            'every step is a shot': 'каждый шаг — как выстрел',
            'born for battles': 'рождена для баттлов',
            'rhythm of the streets in her veins': 'ритм улиц в её крови',
            'she is movement': 'она — движение',
            'aggressive': 'агрессивно',
            'cocky-relaxed': 'дерзко-расслабленно',
            'playful': 'игриво',
            'smooth-evil': 'плавно-злой',
            'royal': 'по-королевски',
            'challenging': 'с вызовом',
            'funky': 'фанково',
            'chill': 'чиллово',
            'bold': 'дерзко',
            'powerful': 'мощно',
            'soulful': 'с душой',
            'accented': 'с акцентом',
            'sharp': 'резко',
            'soft': 'мягко',
            'confident': 'уверенно',
            'cheeky': 'нахально',
            'energetic': 'энергично',
            'calm-dangerous': 'спокойно-опасно',
            'fast tempo': 'быстрый темп',
            'medium/groovy tempo': 'средний/грувовый темп',
            'slow/chill tempo': 'медленный/чилловый темп',
            'aggressive · fast tempo': 'агрессивно · быстрый темп',
            'aggressive · medium/groovy tempo': 'агрессивно · средний/грувовый темп',
            'aggressive · slow/chill tempo': 'агрессивно · медленный/чилловый темп',
            'cocky-relaxed · fast tempo': 'дерзко-расслабленно · быстрый темп',
            'cocky-relaxed · medium/groovy tempo': 'дерзко-расслабленно · средний/грувовый темп',
            'cocky-relaxed · slow/chill tempo': 'дерзко-расслабленно · медленный/чилловый темп',
            'playful · fast tempo': 'игриво · быстрый темп',
            'playful · medium/groovy tempo': 'игриво · средний/грувовый темп',
            'playful · slow/chill tempo': 'игриво · медленный/чилловый темп',
            'smooth-evil · fast tempo': 'плавно-злой · быстрый темп',
            'smooth-evil · medium/groovy tempo': 'плавно-злой · средний/грувовый темп',
            'smooth-evil · slow/chill tempo': 'плавно-злой · медленный/чилловый темп',
            'royal · fast tempo': 'по-королевски · быстрый темп',
            'royal · medium/groovy tempo': 'по-королевски · средний/грувовый темп',
            'royal · slow/chill tempo': 'по-королевски · медленный/чилловый темп',
            'challenging · fast tempo': 'с вызовом · быстрый темп',
            'challenging · medium/groovy tempo': 'с вызовом · средний/грувовый темп',
            'challenging · slow/chill tempo': 'с вызовом · медленный/чилловый темп',
            'funky · fast tempo': 'фанково · быстрый темп',
            'funky · medium/groovy tempo': 'фанково · средний/грувовый темп',
            'funky · slow/chill tempo': 'фанково · медленный/чилловый темп',
            'chill · fast tempo': 'чиллово · быстрый темп',
            'chill · medium/groovy tempo': 'чиллово · средний/грувовый темп',
            'chill · slow/chill tempo': 'чиллово · медленный/чилловый темп',
            'bold · fast tempo': 'дерзко · быстрый темп',
            'bold · medium/groovy tempo': 'дерзко · средний/грувовый темп',
            'bold · slow/chill tempo': 'дерзко · медленный/чилловый темп',
            'powerful · fast tempo': 'мощно · быстрый темп',
            'powerful · medium/groovy tempo': 'мощно · средний/грувовый темп',
            'powerful · slow/chill tempo': 'мощно · медленный/чилловый темп',
            'soulful · fast tempo': 'с душой · быстрый темп',
            'soulful · medium/groovy tempo': 'с душой · средний/грувовый темп',
            'soulful · slow/chill tempo': 'с душой · медленный/чилловый темп',
            'accented · fast tempo': 'с акцентом · быстрый темп',
            'accented · medium/groovy tempo': 'с акцентом · средний/грувовый темп',
            'accented · slow/chill tempo': 'с акцентом · медленный/чилловый темп',
            'sharp · fast tempo': 'резко · быстрый темп',
            'sharp · medium/groovy tempo': 'резко · средний/грувовый темп',
            'sharp · slow/chill tempo': 'резко · медленный/чилловый темп',
            'soft · fast tempo': 'мягко · быстрый темп',
            'soft · medium/groovy tempo': 'мягко · средний/грувовый темп',
            'soft · slow/chill tempo': 'мягко · медленный/чилловый темп',
            'confident · fast tempo': 'уверенно · быстрый темп',
            'confident · medium/groovy tempo': 'уверенно · средний/грувовый темп',
            'confident · slow/chill tempo': 'уверенно · медленный/чилловый темп',
            'cheeky · fast tempo': 'нахально · быстрый темп',
            'cheeky · medium/groovy tempo': 'нахально · средний/грувовый темп',
            'cheeky · slow/chill tempo': 'нахально · медленный/чилловый темп',
            'energetic · fast tempo': 'энергично · быстрый темп',
            'energetic · medium/groovy tempo': 'энергично · средний/грувовый темп',
            'energetic · slow/chill tempo': 'энергично · медленный/чилловый темп',
            'calm-dangerous · fast tempo': 'спокойно-опасно · быстрый темп',
            'calm-dangerous · medium/groovy tempo': 'спокойно-опасно · средний/грувовый темп',
            'calm-dangerous · slow/chill tempo': 'спокойно-опасно · медленный/чилловый темп'
        };

        function translate(text) {
            if (translations[text]) return translations[text];
            for (let key in translations) {
                if (text.includes(key)) {
                    return text.replace(key, translations[key]);
                }
            }
            return text;
        }

        // ===== DOM =====
        const form = document.getElementById('form');
        const resultBox = document.getElementById('resultBox');
        const battleName = document.getElementById('battleName');
        const battleSub = document.getElementById('battleSub');
        const stepMain = document.getElementById('stepMain');
        const stepDesc = document.getElementById('stepDesc');
        const tagline = document.getElementById('tagline');
        const generateBtn = document.getElementById('generateBtn');
        const randomBtn = document.getElementById('randomBtn');
        const shareBtn = document.getElementById('shareBtn');
        const downloadBtn = document.getElementById('downloadBtn');

        const firstNameInput = document.getElementById('firstName');
        const lastNameInput = document.getElementById('lastName');
        const cityInput = document.getElementById('city');
        const genderInput = document.getElementById('gender');
        const birthdateInput = document.getElementById('birthdate');

        let lastCard = null;

        async function showCard(firstName, lastName, city, gender, birthdate) {
            generateBtn.disabled = true;
            randomBtn.disabled = true;
            generateBtn.textContent = '⚔ SLICING... ⚔';
            resultBox.classList.remove('show');
            await triggerKatana();
            
            const card = generateBattleCard(firstName, lastName, city, gender, birthdate);
            lastCard = card;
            
            // ===== БАТТЛ-ИМЯ + ПЕРЕВОД =====
            const nameText = card.name;
            const nameRu = translateName(nameText);
            battleName.innerHTML = '';
            const nameNode = document.createTextNode(nameText);
            battleName.appendChild(nameNode);
            const nameSpan = document.createElement('span');
            nameSpan.className = 'ru';
            nameSpan.textContent = nameRu;
            battleName.appendChild(nameSpan);
            
            // ===== ПОД НИКНЕЙМОМ (TAGLINE) =====
            const subText = card.tagline;
            const subRu = translate(subText);
            battleSub.innerHTML = '';
            const subNode = document.createTextNode(subText);
            battleSub.appendChild(subNode);
            const subSpan = document.createElement('span');
            subSpan.className = 'ru';
            subSpan.textContent = subRu;
            battleSub.appendChild(subSpan);
            
            // ===== НАЗВАНИЕ ДВИЖЕНИЯ =====
            stepMain.textContent = card.step;
            
            // ===== ОПИСАНИЕ СТЕПА =====
            const descText = card.desc;
            const descRu = translate(descText);
            stepDesc.innerHTML = '';
            const descNode = document.createTextNode(descText);
            stepDesc.appendChild(descNode);
            const descSpan = document.createElement('span');
            descSpan.className = 'ru';
            descSpan.textContent = descRu;
            stepDesc.appendChild(descSpan);
            
            // ===== ТЕГ В ФУТЕРЕ =====
            const tagText = card.tagline;
            const tagRu = translate(tagText);
            tagline.textContent = tagText;
            const footerSpan = document.querySelector('.footer-tag .ru');
            if (footerSpan) footerSpan.textContent = tagRu;
            
            resultBox.classList.add('show');
            resultBox.scrollIntoView({ behavior: 'smooth', block: 'start' });
            
            generateBtn.disabled = false;
            randomBtn.disabled = false;
            generateBtn.textContent = '⚡ Generate';
            shareBtn.textContent = '📋 Share';
            shareBtn.classList.remove('copied');
        }

        form.addEventListener('submit', async function(e) {
            e.preventDefault();
            const firstName = firstNameInput.value.trim();
            const lastName = lastNameInput.value.trim();
            const city = cityInput.value.trim();
            const gender = genderInput.value;
            const birthdate = birthdateInput.value;
            if (!firstName || !lastName || !birthdate) {
                alert('Please fill in first name, last name, and birth date!');
                return;
            }
            await showCard(firstName, lastName, city, gender, birthdate);
        });

        randomBtn.addEventListener('click', async function() {
            const data = generateRandomCard();
            firstNameInput.value = data.firstName;
            lastNameInput.value = data.lastName;
            cityInput.value = data.city;
            genderInput.value = data.gender;
            birthdateInput.value = data.birthdate;
            await showCard(data.firstName, data.lastName, data.city, data.gender, data.birthdate);
        });

        shareBtn.addEventListener('click', function() {
            if (!lastCard) return;
            const text = `⚔ PROTECT YA'NECK ⚔\n\n🏆 Battle name: ${lastCard.name}\n🔥 Signature step: ${lastCard.step}\n🎯 Style: ${lastCard.desc}\n🍌 ${lastCard.tagline}\n\n#ProtectYaNeck #BattleName #HipHop`;
            navigator.clipboard.writeText(text).then(() => {
                shareBtn.textContent = '✅ Copied!';
                shareBtn.classList.add('copied');
                setTimeout(() => { shareBtn.textContent = '📋 Share'; shareBtn.classList.remove('copied'); }, 3000);
            }).catch(() => {
                const textarea = document.createElement('textarea');
                textarea.value = text;
                document.body.appendChild(textarea);
                textarea.select();
                document.execCommand('copy');
                document.body.removeChild(textarea);
                shareBtn.textContent = '✅ Copied!';
                shareBtn.classList.add('copied');
                setTimeout(() => { shareBtn.textContent = '📋 Share'; shareBtn.classList.remove('copied'); }, 3000);
            });
        });

        downloadBtn.addEventListener('click', function() {
            if (!lastCard) return;
            const exportEl = document.getElementById('cardForExport');
            const originalBg = exportEl.style.background;
            exportEl.style.background = '#f5f5f5';
            exportEl.style.borderRadius = '2rem';
            exportEl.style.padding = '0.5rem';
            html2canvas(exportEl, {
                scale: 2,
                backgroundColor: '#ffffff',
                borderRadius: '2rem',
                allowTaint: true,
                useCORS: true,
                logging: false,
                width: exportEl.scrollWidth,
                height: exportEl.scrollHeight,
            }).then(canvas => {
                exportEl.style.background = originalBg;
                exportEl.style.borderRadius = '';
                exportEl.style.padding = '';
                const link = document.createElement('a');
                link.download = `battle-card-${Date.now()}.png`;
                link.href = canvas.toDataURL('image/png');
                link.click();
            }).catch(err => {
                exportEl.style.background = originalBg;
                exportEl.style.borderRadius = '';
                exportEl.style.padding = '';
                alert('Could not create image. Try again.');
                console.error(err);
            });
        });

        if (!window.html2canvas) {
            const script = document.createElement('script');
            script.src = 'https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js';
            document.head.appendChild(script);
        }
    })();
</script>

</body>
</html>
