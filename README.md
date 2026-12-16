<!DOCTYPE html>
<html lang="ru">
<head>
 <meta charset="UTF-8">
 <meta name="viewport" content="width=device-width, initial-scale=1.0">
 <title>Престиж Моторс | Элитный Автосалон</title>
 <style>
 :root { --main: #ff512f; --second: #dd2476; --dark: #0f0f1b; --glass: rgba(255,255,255,0.1); }
  { box-sizing: border-box; }
 html { scroll-behavior: smooth; }
 body { margin: 0; font-family: 'Segoe UI', Arial, sans-serif; background: #050505; color: white; }

 / Меню /
 nav { display: flex; justify-content: space-between; align-items: center; padding: 18px 5%; background: rgba(0,0,0,0.85); backdrop-filter: blur(10px); position: sticky; top: 0; z-index: 1000; border-bottom: 1px solid var(--main); flex-wrap: wrap; gap: 10px; }
 .logo { font-size: 22px; font-weight: bold; color: var(--main); text-transform: uppercase; letter-spacing: 1px; }
 nav a { color: white; text-decoration: none; margin: 0 12px; transition: 0.3s; font-weight: 500; }
 nav a:hover { color: var(--main); }

 / Герой /
 header { height: 70vh; display: flex; flex-direction: column; justify-content: center; align-items: center; background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=1600'); background-size: cover; background-position: center; text-align: center; padding: 0 20px; }
 h1 { font-size: 3rem; margin-bottom: 10px; text-shadow: 0 0 20px var(--main); }
 header p { font-size: 1.2rem; color: #ddd; }

 / Каталог /
 .catalog-section { padding: 50px 5%; }
 .filters { display: flex; justify-content: center; gap: 15px; margin-bottom: 40px; flex-wrap: wrap; }
 .btn { padding: 12px 28px; border: 1px solid transparent; cursor: pointer; border-radius: 30px; font-weight: bold; background: var(--glass); color: white; transition: 0.3s; font-size: 15px; }
 .btn:hover, .btn.active { background: var(--main); border-color: white; }

 .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; }
 .card { background: #1a1a1a; border-radius: 20px; overflow: hidden; border: 1px solid #333; transition: 0.4s; }
 .card:hover { transform: translateY(-10px); border-color: var(--main); box-shadow: 0 10px 30px rgba(255,81,47,0.3); }
 .card img { width: 100%; height: 220px; object-fit: cover; display: block; background: #222; }
 .card-body { padding: 20px; }
 .card-body h3 { margin: 0 0 8px; }
 .price { color: var(--main); font-size: 1.4rem; font-weight: bold; display: block; margin: 10px 0; }

 / Доп. секции /
 .info-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 40px; padding: 50px 5%; background: #0a0a0a; }
 .info-grid h2 { color: var(--main); }
 .info-grid ul { line-height: 1.9; color: #ccc; }

 footer { padding: 40px 20px; text-align: center; border-top: 1px solid #333; color: #aaa; }
 footer a { color: var(--main); text-decoration: none; }

 @media (max-width: 700px) {
 .info-grid { grid-template-columns: 1fr; }
 h1 { font-size: 2rem; }
 }
 </style>
</head>
<body>

<nav>
 <div class="logo">Prestige Motors</div>
 <div>
 <a href="#home">Главная</a>
 <a href="#catalog">Каталог</a>
 <a href="#jobs">Вакансии</a>
 <a href="#contacts">Контакты</a>
 </div>
</nav>

<header id="home">
 <h1>Выбирай лучшее</h1>
 <p>Более 500 премиальных автомобилей в наличии</p>
</header>

<section class="catalog-section" id="catalog">
 <div class="filters">
 <button class="btn active" onclick="filter('all', this)">Все</button>
 <button class="btn" onclick="filter('sedan', this)">Седан</button>
 <button class="btn" onclick="filter('suv', this)">Внедорожник</button>
 <button class="btn" onclick="filter('sport', this)">Спорткар</button>
 </div>
 <div class="grid" id="grid"></div>
</section>

<section class="info-grid" id="jobs">
 <div>
 <h2>Хотите работать у нас?</h2>
 <p>Мы ищем амбициозных менеджеров. Предлагаем высокий % от продаж и карьерный рост.</p>
 <button class="btn" style="margin-top:15px;">Отправить резюме</button>
 </div>
 <div>
 <h2>Наши гарантии</h2>
 <ul>
 <li>Юридическая чистота всех авто</li>
 <li>Честный тест-драйв</li>
 <li>Полная диагностика в подарок</li>
 </ul>
 </div>
</section>

<footer id="contacts">
 <p>📞 +7 (800) 555-35-35 &nbsp;|&nbsp; 📧 <a href="mailto:info@prestige.ru">info@prestige.ru</a></p>
 <p>📍 г. Ленинградская область, трасса М-11, км 45</p>
 <p>&copy; 2026 Престиж Моторс. Все права защищены.</p>
</footer>

<script>
 const cars = [
 { name: "BMW M5 Competition", type: "sport", price: "8 900 000 ₽", img: "https://images.unsplash.com/photo-1555215695-3004980ad54e?q=80&w=600" },
 { name: "Mercedes G-Class", type: "suv", price: "18 500 000 ₽", img: "https://images.unsplash.com/photo-1520031441872-2d5d2c1ab2b2?q=80&w=600" },
 { name: "Toyota Camry", type: "sedan", price: "3 200 000 ₽", img: "https://images.unsplash.com/photo-1621007947382-bb3c3994e3fb?q=80&w=600" },
 { name: "Audi RS6 Avant", type: "sedan", price: "11 200 000 ₽", img: "https://images.unsplash.com/photo-1605559424843-9e4c228bf1c2?q=80&w=600" },
 { name: "Porsche 911", type: "sport", price: "14 000 000 ₽", img: "https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=600" },
 { name: "Hyundai Tucson", type: "suv", price: "3 500 000 ₽", img: "https://images.unsplash.com/photo-1623869674879-9f763c4b4b3b?q=80&w=600" }
 ];

 function render(list) {
 const grid = document.getElementById('grid');
 grid.innerHTML = list.map(c => `
 <div class="card">
 <img src="${c.img}" alt="${c.name}" onerror="this.src='https://via.placeholder.com/600x400/1a1a1a/ff512f?text=Фото+недоступно'">
 <div class="card-body">
 <h3>${c.name}</h3>
 <span class="price">${c.price}</span>
 <button class="btn" style="width:100%">Подробнее</button>
 </div>
 </div>
 `).join('');
 }

 function filter(type, btn) {
 document.querySelectorAll('.filters .btn').forEach(b => b.classList.remove('active'));
 btn.classList.add('active');
 render(type === 'all' ? cars : cars.filter(c => c.type === type));
 }

 render(cars);
</script>
</body>
</html>
```

Что исправлено:

- Меню работает: у секции «Вакансии» теперь `id="jobs"`, у подвала — `id="contacts"`. Плюс добавил `scroll-behavior: smooth`, чтобы переход был плавным, а не резким прыжком.
- Фото на месте: ссылки на изображения заменены на рабочие. Если какая-то картинка всё же не загрузится (например, нет интернета), вместо пустого места появится серая заглушка с надписью «Фото недоступно» — сайт не «поедет».

Одно честное уточнение: ссылки ведут на фотосток Unsplash, и я не могу гарантировать, что на каждом снимке именно та модель, что подписана в карточке — на бесплатных фотостоках подписи часто обобщённые. Если нужно точное совпадение «фото = модель», возьми снимки с официальных сайтов производителей и подставь их адреса в поле `img`.
