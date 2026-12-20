<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101010">
<meta name="description" content="PREMIUM CARS — каталог современных автомобилей премиальных и мировых брендов.">
<title>PREMIUM CARS</title>

<style>
:root {
--gold: #e0a526;
--bg: #101010;
--header: rgba(15,15,15,.96);
--card: #1b1b1b;
--card-hover: #272727;
--text: #f5f5f5;
--muted: #999;
--border: #303030;
--input: #1b1b1b;
--hero-overlay: rgba(0,0,0,.68);
--modal: #1b1b1b;
--spec: #292929;
--logo-filter: brightness(0) invert(1);
}

body.light-theme {
--bg: #f2f2f2;
--header: rgba(255,255,255,.96);
--card: #fff;
--card-hover: #f0f0f0;
--text: #171717;
--muted: #666;
--border: #ddd;
--input: #fff;
--hero-overlay: rgba(0,0,0,.35);
--modal: #fff;
--spec: #eee;
--logo-filter: brightness(0);
}

* {
margin: 0;
padding: 0;
box-sizing: border-box;
}

html {
scroll-behavior: smooth;
}

body {
background: var(--bg);
color: var(--text);
font-family: Arial, Helvetica, sans-serif;
min-height: 100vh;
transition: background .25s, color .25s;
}

button, input {
font: inherit;
}

button {
cursor: pointer;
}

button:focus-visible,
input:focus-visible {
outline: 2px solid var(--gold);
outline-offset: 3px;
}

header {
min-height: 76px;
display: flex;
align-items: center;
justify-content: center;
padding: 12px 25px;
background: var(--header);
border-bottom: 1px solid var(--border);
position: sticky;
top: 0;
z-index: 10;
backdrop-filter: blur(12px);
}

.logo {
color: var(--gold);
font-size: 25px;
font-weight: 900;
letter-spacing: 4px;
}

.theme-button {
position: absolute;
right: 25px;
padding: 10px 15px;
color: var(--text);
background: var(--card);
border: 1px solid var(--border);
border-radius: 8px;
transition: .2s;
}

.theme-button:hover {
border-color: var(--gold);
color: var(--gold);
}

main {
max-width: 1300px;
margin: 0 auto;
padding: 28px 25px 65px;
}

.hero {
min-height: 320px;
margin-bottom: 38px;
padding: 50px 40px;
border-radius: 16px;
display: flex;
align-items: center;
background:
linear-gradient(90deg, var(--hero-overlay), rgba(0,0,0,.12)),
url("https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?auto=format&fit=crop&w=1800&q=90")
center 55% / cover no-repeat;
border: 1px solid var(--border);
}

.hero h1 {
max-width: 650px;
color: white;
font-size: clamp(32px, 5vw, 55px);
letter-spacing: 1px;
line-height: 1.15;
text-shadow: 0 2px 15px rgba(0,0,0,.5);
}

.hero h1 span {
color: var(--gold);
}

.section-heading {
display: flex;
align-items: center;
justify-content: space-between;
gap: 15px;
margin-bottom: 22px;
}

.section-heading h2 {
font-size: 26px;
}

.gold {
color: var(--gold);
}

.search {
width: 100%;
padding: 15px 18px;
margin-bottom: 25px;
background: var(--input);
color: var(--text);
border: 1px solid var(--border);
border-radius: 9px;
outline: none;
transition: .2s;
}

.search:focus {
border-color: var(--gold);
}

.search::placeholder {
color: var(--muted);
}

.brand-grid {
display: grid;
grid-template-columns: repeat(5, minmax(0, 1fr));
gap: 17px;
}

.brand-card {
min-height: 150px;
padding: 18px;
display: flex;
flex-direction: column;
justify-content: center;
align-items: center;
gap: 14px;
background: var(--card);
border: 1px solid var(--border);
border-radius: 12px;
color: var(--text);
transition: .25s;
-webkit-tap-highlight-color: transparent;
}

.brand-card:hover {
transform: translateY(-5px);
background: var(--card-hover);
border-color: var(--gold);
}

.brand-logo {
width: 78px;
height: 65px;
object-fit: contain;
filter: var(--logo-filter);
}

.brand-fallback {
width: 78px;
height: 65px;
display: grid;
place-items: center;
color: var(--text);
font-size: 23px;
font-weight: bold;
border: 1px solid var(--border);
border-radius: 8px;
}

.brand-name {
font-size: 14px;
font-weight: bold;
text-align: center;
}

#modelsSection {
display: none;
}

.back-button {
padding: 11px 17px;
color: var(--gold);
background: transparent;
border: 1px solid var(--gold);
border-radius: 8px;
transition: .2s;
}

.back-button:hover {
color: #111;
background: var(--gold);
}

.models-grid {
display: grid;
grid-template-columns: repeat(3, minmax(0, 1fr));
gap: 20px;
}

.car-card {
overflow: hidden;
display: flex;
flex-direction: column;
background: var(--card);
border: 1px solid var(--border);
border-radius: 13px;
transition: .25s;
}

.car-card:hover {
transform: translateY(-4px);
border-color: var(--gold);
}

.car-image {
display: block;
width: 100%;
height: 190px;
object-fit: cover;
background: var(--card-hover);
transition: transform .35s;
}

.car-card:hover .car-image {
transform: scale(1.025);
}

.car-image-fallback {
height: 190px;
display: grid;
place-items: center;
background: var(--card-hover);
color: var(--muted);
font-size: 25px;
letter-spacing: 3px;
}

.car-info {
padding: 18px;
display: flex;
flex-direction: column;
flex: 1;
}

.car-info h3 {
font-size: 19px;
margin-bottom: 10px;
}

.car-info p {
min-height: 40px;
color: var(--muted);
font-size: 13px;
line-height: 1.5;
margin-bottom: 17px;
}

.details-button {
width: 100%;
margin-top: auto;
min-height: 44px;
padding: 12px;
background: var(--gold);
color: #111;
border: none;
border-radius: 7px;
font-weight: bold;
transition: .2s;
}

.details-button:hover {
background: #f3bd48;
}

.empty-message {
grid-column: 1 / -1;
padding: 35px;
text-align: center;
color: var(--muted);
background: var(--card);
border-radius: 10px;
}

.modal {
display: none;
position: fixed;
inset: 0;
z-index: 20;
padding: 20px;
align-items: center;
justify-content: center;
overflow-y: auto;
background: rgba(0,0,0,.8);
}

.modal.open {
display: flex;
}

.modal-content {
position: relative;
width: 100%;
max-width: 650px;
max-height: calc(100vh - 40px);
overflow-y: auto;
overscroll-behavior: contain;
padding: 28px;
background: var(--modal);
border: 1px solid rgba(224,165,38,.5);
border-radius: 14px;
animation: modalAppear .2s ease;
}

@keyframes modalAppear {
from {
opacity: 0;
transform: translateY(12px) scale(.98);
}
to {
opacity: 1;
transform: translateY(0) scale(1);
}
}

.close-modal {
position: absolute;
top: 12px;
right: 15px;
width: 35px;
height: 35px;
border: none;
border-radius: 50%;
background: var(--spec);
color: var(--text);
font-size: 23px;
}

.close-modal:hover {
background: var(--gold);
color: #111;
}

.modal h2 {
margin: 8px 40px 18px 0;
color: var(--gold);
font-size: 25px;
}

.modal-description {
margin-bottom: 20px;
color: var(--muted);
line-height: 1.6;
}

.spec-list {
display: grid;
grid-template-columns: 1fr 1fr;
gap: 12px;
}

.spec-item {
padding: 14px;
background: var(--spec);
border-radius: 8px;
}

.spec-item span {
display: block;
margin-bottom: 7px;
color: var(--muted);
font-size: 12px;
}

.spec-item strong {
font-size: 15px;
color: var(--text);
}

.modal-note {
margin-top: 18px;
color: var(--muted);
font-size: 12px;
line-height: 1.5;
}

footer {
padding: 25px;
text-align: center;
color: var(--muted);
border-top: 1px solid var(--border);
font-size: 13px;
}

@media (max-width: 1000px) {
.brand-grid {
grid-template-columns: repeat(4, minmax(0, 1fr));
}
.models-grid {
grid-template-columns: repeat(2, minmax(0, 1fr));
}
}

@media (max-width: 650px) {
header {
min-height: 68px;
padding: 12px;
}
.logo {
font-size: 19px;
letter-spacing: 2px;
}
.theme-button {
right: 10px;
padding: 8px;
font-size: 12px;
}
main {
padding: 20px 14px 45px;
}
.hero {
min-height: 230px;
padding: 25px 20px;
margin-bottom: 28px;
background-position: center;
}
.brand-grid {
grid-template-columns: repeat(2, minmax(0, 1fr));
gap: 12px;
}
.brand-card {
min-height: 125px;
}
.models-grid {
grid-template-columns: 1fr;
}
.section-heading {
align-items: flex-start;
flex-direction: column;
}
.spec-list {
grid-template-columns: 1fr;
}
.modal-content {
padding: 22px 17px;
}
}

@media (max-width: 400px) {
.logo {
font-size: 16px;
letter-spacing: 1px;
}
.theme-button {
font-size: 11px;
padding: 7px;
}
.hero h1 {
font-size: 32px;
}
.brand-logo,
.brand-fallback {
width: 65px;
height: 55px;
}
}

@media (prefers-reduced-motion: reduce) {
*,
*::before,
*::after {
scroll-behavior: auto !important;
animation-duration: .01ms !important;
transition-duration: .01ms !important;
}
}
</style>
</head>

<body>

<header>
<div class="logo">PREMIUM CARS</div>
<button class="theme-button" id="themeButton" type="button"> Светлая</button>
</header>

<main>
<section id="brandsSection">
<div class="hero">
<h1>PREMIUM <span>CARS</span></h1>
</div>

<div class="section-heading">
<h2>Автомобильные <span class="gold">бренды</span></h2>
</div>

<input
id="brandSearch"
class="search"
type="search"
placeholder="Поиск бренда..."
autocomplete="off"
aria-label="Поиск бренда"
>

<div class="brand-grid" id="brandGrid"></div>
</section>

<section id="modelsSection">
<div class="section-heading">
<h2 id="modelsTitle"></h2>
<button class="back-button" id="backButton" type="button">← Назад</button>
</div>

<input
id="modelSearch"
class="search"
type="search"
placeholder="Поиск модели..."
autocomplete="off"
aria-label="Поиск модели"
>

<div class="models-grid" id="modelsGrid"></div>
</section>
</main>

<footer>PREMIUM CARS © 2026</footer>

<div class="modal" id="carModal" aria-hidden="true">
<div
class="modal-content"
role="dialog"
aria-modal="true"
aria-labelledby="modalTitle"
tabindex="-1"
>
<button class="close-modal" id="closeModal" type="button" aria-label="Закрыть">×</button>
<h2 id="modalTitle"></h2>
<p class="modal-description" id="modalDescription"></p>
<div class="spec-list" id="specList"></div>
<p class="modal-note">
Характеристики могут отличаться в зависимости от года выпуска, комплектации и рынка.
</p>
</div>
</div>

<script>
"use strict";

const themeButton = document.getElementById("themeButton");

function applyTheme(theme) {
const isLight = theme === "light";
document.body.classList.toggle("light-theme", isLight);
themeButton.textContent = isLight ? "☾ Тёмная" : " Светлая";
document.documentElement.style.colorScheme = isLight ? "light" : "dark";
document.querySelector('meta[name="theme-color"]').content = isLight ? "#f2f2f2" : "#101010";
}

function getSavedTheme() {
try {
const saved = localStorage.getItem("premiumCarsTheme");
return saved === "light" || saved === "dark" ? saved : "dark";
} catch {
return "dark";
}
}

function saveTheme(theme) {
try {
localStorage.setItem("premiumCarsTheme", theme);
} catch {}
}

applyTheme(getSavedTheme());

themeButton.addEventListener("click", () => {
const newTheme = document.body.classList.contains("light-theme") ? "dark" : "light";
applyTheme(newTheme);
saveTheme(newTheme);
});

const carImages = {
sedan: "https://images.unsplash.com/photo-1555215695-3004980ad54e?auto=format&fit=crop&w=900&q=85",
sport: "https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=900&q=85",
suv: "https://images.unsplash.com/photo-1519641471654-76ce0107ad1b?auto=format&fit=crop&w=900&q=85",
electric: "https://images.unsplash.com/photo-1560958089-b8a1929cea89?auto=format&fit=crop&w=900&q=85"
};

function makeModels(items) {
return items.map(item => ({
name: item[0],
type: item[1],
description: item[2],
year: item[3] || "2025",
engine: item[4] || "Нет данных",
power: item[5] || "Нет данных",
drive: item[6] || "Нет данных",
acceleration: item[7] || "Нет данных",
speed: item[8] || "Нет данных"
}));
}

const brands = [
{
name: "BMW",
logo: "https://cdn.simpleicons.org/bmw",
models: makeModels([
["BMW M5", "sport", "Спортивный бизнес-седан.", "2025", "V8 4.4 л + электромотор", "727 л.с.", "Полный", "3,5 с", "250 км/ч"],
["BMW M5 Touring", "sport", "Спортивный универсал.", "2025", "V8 4.4 л + электромотор", "727 л.с.", "Полный", "3,6 с", "250 км/ч"],
["BMW X5 M Competition", "suv", "Высокопроизводительный кроссовер.", "2025", "V8 4.4 л Twin-Turbo", "625 л.с.", "Полный", "3,9 с", "250 км/ч"],
["BMW i7", "electric", "Электрический представительский седан.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Mercedes-Benz",
logo: "https://cdn.simpleicons.org/mercedes",
models: makeModels([
["Mercedes-AMG GT", "sport", "Спортивный автомобиль AMG.", "2025", "V8 4.0 л", "585 л.с.", "Полный", "3,2 с", "315 км/ч"],
["Mercedes-Benz S-Class W223", "sedan", "Флагманский представительский седан.", "2025", "Зависит от версии", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"],
["Mercedes-AMG G 63", "suv", "Мощный внедорожник AMG.", "2025", "V8 4.0 л", "585 л.с.", "Полный", "4,4 с", "220 км/ч"],
["Mercedes-Benz EQS", "electric", "Электрический представительский автомобиль.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Audi",
logo: "https://cdn.simpleicons.org/audi",
models: makeModels([
["Audi RS 6 Avant", "sport", "Мощный спортивный универсал.", "2025", "V8 4.0 л Twin-Turbo", "600 л.с.", "Полный quattro", "3,6 с", "250 км/ч"],
["Audi RS Q8", "suv", "Спортивный полноразмерный кроссовер.", "2025", "V8 4.0 л", "600 л.с.", "Полный quattro", "3,8 с", "250 км/ч"],
["Audi A8", "sedan", "Представительский седан.", "2025", "Зависит от версии", "Зависит от версии", "Полный quattro", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Porsche",
logo: "https://cdn.simpleicons.org/porsche",
models: makeModels([
["Porsche 911 Carrera", "sport", "Легендарный спортивный автомобиль.", "2025", "Оппозитный 3.0 л", "388 л.с.", "Задний", "4,1 с", "295 км/ч"],
["Porsche Cayenne", "suv", "Спортивный премиальный SUV.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Porsche Taycan", "electric", "Электрический спортивный седан.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Lamborghini",
logo: "https://cdn.simpleicons.org/lamborghini",
models: makeModels([
["Lamborghini Revuelto", "sport", "Гибридный суперкар V12.", "2025", "V12 6.5 л + электромоторы", "1015 л.с.", "Полный", "2,5 с", "Более 350 км/ч"],
["Lamborghini Urus SE", "suv", "Гибридный спортивный SUV.", "2025", "V8 4.0 л + электромотор", "800 л.с.", "Полный", "3,4 с", "312 км/ч"],
["Lamborghini Temerario", "sport", "Гибридный суперкар.", "2025", "V8 4.0 л + электромоторы", "920 л.с.", "Полный", "2,7 с", "Более 340 км/ч"]
])
},
{
name: "Ferrari",
logo: "https://cdn.simpleicons.org/ferrari",
models: makeModels([
["Ferrari 296 GTB", "sport", "Гибридный среднемоторный спорткар.", "2025", "V6 3.0 л + электромотор", "830 л.с.", "Задний", "2,9 с", "Более 330 км/ч"],
["Ferrari Purosangue", "suv", "Четырёхдверный автомобиль Ferrari.", "2025", "V12 6.5 л", "725 л.с.", "Полный", "3,3 с", "310 км/ч"],
["Ferrari SF90 Stradale", "sport", "Подключаемый гибридный суперкар.", "2025", "V8 4.0 л + электромоторы", "1000 л.с.", "Полный", "2,5 с", "340 км/ч"]
])
},
{
name: "Rolls-Royce",
logo: "https://cdn.simpleicons.org/rollsroyce",
models: makeModels([
["Rolls-Royce Ghost", "sedan", "Представительский автомобиль класса люкс.", "2025", "V12 6.75 л", "571 л.с.", "Полный", "4,8 с", "250 км/ч"],
["Rolls-Royce Cullinan", "suv", "Роскошный полноразмерный внедорожник.", "2025", "V12 6.75 л", "571 л.с.", "Полный", "5,2 с", "250 км/ч"],
["Rolls-Royce Spectre", "electric", "Электрическое купе класса люкс.", "2025", "Электрическая установка", "585 л.с.", "Полный", "4,5 с", "250 км/ч"]
])
},
{
name: "Bentley",
logo: "https://cdn.simpleicons.org/bentley",
models: makeModels([
["Bentley Continental GT", "sport", "Премиальный гран-турер.", "2025", "V8 4.0 л + электромотор", "782 л.с.", "Полный", "3,2 с", "335 км/ч"],
["Bentley Bentayga", "suv", "Роскошный внедорожник.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Bentley Flying Spur", "sedan", "Представительский седан.", "2025", "Гибридная установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Dodge",
logo: "https://cdn.simpleicons.org/dodge",
models: makeModels([
["Dodge Durango SRT", "suv", "Мощный американский SUV.", "2025", "V8 6.4 л", "475 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Dodge Charger Daytona", "electric", "Электрический спортивный автомобиль.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Dodge Challenger", "sport", "Американский спортивный автомобиль.", "2023", "V8 6.4 л", "485 л.с.", "Задний", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Toyota",
logo: "https://cdn.simpleicons.org/toyota",
models: makeModels([
["Toyota Land Cruiser 300", "suv", "Большой рамный внедорожник.", "2025", "V6 3.5 л Twin-Turbo", "415 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Toyota Camry", "sedan", "Популярный бизнес-седан.", "2025", "Гибридная установка 2.5 л", "Зависит от рынка", "Передний / полный", "Зависит от версии", "Зависит от версии"],
["Toyota Supra", "sport", "Спортивное купе.", "2025", "Рядный 6-цилиндровый 3.0 л", "340 л.с.", "Задний", "4,3 с", "250 км/ч"]
])
},
{
name: "Lexus",
logo: "https://cdn.simpleicons.org/lexus",
models: makeModels([
["Lexus LX 600", "suv", "Флагманский внедорожник.", "2025", "V6 3.5 л Twin-Turbo", "415 л.с.", "Полный", "Около 6,9 с", "Около 210 км/ч"],
["Lexus LS 500", "sedan", "Представительский седан.", "2025", "V6 3.5 л Twin-Turbo", "415 л.с.", "Задний / полный", "Около 4,9 с", "250 км/ч"],
["Lexus RX 500h", "suv", "Гибридный премиальный кроссовер.", "2025", "Гибрид 2.4 л Turbo", "371 л.с.", "Полный", "6,2 с", "Около 210 км/ч"]
])
},
{
name: "Nissan",
logo: "https://cdn.simpleicons.org/nissan",
models: makeModels([
["Nissan GT-R", "sport", "Японский спортивный автомобиль.", "2024", "V6 3.8 л Twin-Turbo", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Nissan Patrol", "suv", "Большой внедорожник.", "2025", "V6 3.5 л Twin-Turbo", "Зависит от рынка", "Полный", "Зависит от версии", "Зависит от версии"],
["Nissan Z", "sport", "Современное спортивное купе.", "2025", "V6 3.0 л Twin-Turbo", "405 л.с.", "Задний", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Honda",
logo: "https://cdn.simpleicons.org/honda",
models: makeModels([
["Honda Civic Type R", "sport", "Спортивный компактный хэтчбек.", "2025", "2.0 л Turbo", "330 л.с.", "Передний", "Около 5,4 с", "Около 275 км/ч"],
["Honda CR-V", "suv", "Семейный кроссовер.", "2025", "Зависит от версии", "Зависит от рынка", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Volkswagen",
logo: "https://cdn.simpleicons.org/volkswagen",
models: makeModels([
["Volkswagen Golf R", "sport", "Заряженный хэтчбек.", "2025", "2.0 л TSI", "333 л.с.", "Полный", "4,6 с", "270 км/ч"],
["Volkswagen Touareg", "suv", "Большой премиальный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Ford",
logo: "https://cdn.simpleicons.org/ford",
models: makeModels([
["Ford Mustang Dark Horse", "sport", "Спортивное купе с V8.", "2025", "V8 5.0 л", "500 л.с.", "Задний", "Зависит от трансмиссии", "Зависит от версии"],
["Ford F-150 Raptor", "suv", "Мощный внедорожный пикап.", "2025", "V6 3.5 л EcoBoost", "450 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Ford Bronco", "suv", "Внедорожник для бездорожья.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Tesla",
logo: "https://cdn.simpleicons.org/tesla",
models: makeModels([
["Tesla Model S Plaid", "electric", "Высокопроизводительный электрический седан.", "2025", "Три электромотора", "1020 л.с.", "Полный", "Около 2,1 с", "322 км/ч"],
["Tesla Model Y", "electric", "Электрический семейный кроссовер.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"],
["Tesla Cybertruck", "electric", "Электрический пикап.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Xiaomi",
logo: "https://cdn.simpleicons.org/xiaomi",
models: makeModels([
["Xiaomi SU7", "electric", "Электрический спортивный седан.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"],
["Xiaomi YU7", "electric", "Электрический кроссовер.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Zeekr",
logo: "https://cdn.simpleicons.org/zeekr",
models: makeModels([
["Zeekr 001 FR", "electric", "Высокопроизводительный электрический лифтбек.", "2025", "Четыре электромотора", "1265 л.с.", "Полный", "2,02 с", "280 км/ч"],
["Zeekr 9X", "suv", "Крупный премиальный гибридный SUV.", "2025", "Гибридная установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Zeekr 7X", "electric", "Электрический кроссовер.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Maserati",
logo: "https://cdn.simpleicons.org/maserati",
models: makeModels([
["Maserati MC20", "sport", "Итальянский среднемоторный суперкар.", "2025", "V6 3.0 л Nettuno", "630 л.с.", "Задний", "2,9 с", "325 км/ч"],
["Maserati Grecale", "suv", "Премиальный спортивный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "McLaren",
logo: "https://cdn.simpleicons.org/mclaren",
models: makeModels([
["McLaren 750S", "sport", "Лёгкий британский суперкар.", "2025", "V8 4.0 л Twin-Turbo", "750 л.с.", "Задний", "2,8 с", "332 км/ч"],
["McLaren Artura", "sport", "Гибридный суперкар.", "2025", "V6 3.0 л + электромотор", "700 л.с.", "Задний", "3,0 с", "330 км/ч"]
])
},
{
name: "Aston Martin",
logo: "https://cdn.simpleicons.org/astonmartin",
models: makeModels([
["Aston Martin DB12", "sport", "Британский спортивный гран-турер.", "2025", "V8 4.0 л Twin-Turbo", "680 л.с.", "Задний", "3,6 с", "325 км/ч"],
["Aston Martin DBX707", "suv", "Мощный спортивный внедорожник.", "2025", "V8 4.0 л Twin-Turbo", "707 л.с.", "Полный", "3,3 с", "310 км/ч"]
])
},
{
name: "Bugatti",
logo: "https://cdn.simpleicons.org/bugatti",
models: makeModels([
["Bugatti Chiron", "sport", "Гиперкар с двигателем W16.", "2024", "W16 8.0 л", "1500 л.с.", "Полный", "2,4 с", "420 км/ч"],
["Bugatti Tourbillon", "sport", "Гибридный гиперкар.", "2026", "V16 8.3 л + электромоторы", "1800 л.с.", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Subaru",
logo: "https://cdn.simpleicons.org/subaru",
models: makeModels([
["Subaru WRX", "sport", "Спортивный седан с полным приводом.", "2025", "2.4 л Turbo", "271 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Subaru Outback", "suv", "Универсал повышенной проходимости.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Mazda",
logo: "https://cdn.simpleicons.org/mazda",
models: makeModels([
["Mazda MX-5", "sport", "Лёгкий спортивный родстер.", "2025", "2.0 л", "184 л.с.", "Задний", "Зависит от версии", "Зависит от версии"],
["Mazda CX-90", "suv", "Большой семейный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Kia",
logo: "https://cdn.simpleicons.org/kia",
models: makeModels([
["Kia EV6 GT", "electric", "Спортивный электрический кроссовер.", "2025", "Электрическая установка", "585 л.с.", "Полный", "3,5 с", "260 км/ч"],
["Kia Sportage", "suv", "Популярный семейный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Hyundai",
logo: "https://cdn.simpleicons.org/hyundai",
models: makeModels([
["Hyundai IONIQ 5 N", "electric", "Спортивный электрический автомобиль.", "2025", "Два электромотора", "650 л.с.", "Полный", "3,4 с", "260 км/ч"],
["Hyundai Santa Fe", "suv", "Семейный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Chevrolet",
logo: "https://cdn.simpleicons.org/chevrolet",
models: makeModels([
["Chevrolet Corvette Z06", "sport", "Американский среднемоторный спорткар.", "2025", "V8 5.5 л", "670 л.с.", "Задний", "2,6 с", "315 км/ч"],
["Chevrolet Tahoe", "suv", "Большой американский внедорожник.", "2025", "V8 5.3 л", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Jeep",
logo: "https://cdn.simpleicons.org/jeep",
models: makeModels([
["Jeep Wrangler", "suv", "Легендарный внедорожник.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Jeep Grand Cherokee", "suv", "Премиальный внедорожник.", "2025", "Зависит от версии", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Cadillac",
logo: "https://cdn.simpleicons.org/cadillac",
models: makeModels([
["Cadillac Escalade", "suv", "Большой роскошный внедорожник.", "2025", "V8 6.2 л", "420 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Cadillac Lyriq", "electric", "Электрический премиальный кроссовер.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Genesis",
logo: "https://cdn.simpleicons.org/genesis",
models: makeModels([
["Genesis G90", "sedan", "Представительский премиальный седан.", "2025", "V6 3.5 л Turbo", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Genesis GV80", "suv", "Премиальный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "BYD",
logo: "https://cdn.simpleicons.org/byd",
models: makeModels([
["BYD Yangwang U8", "suv", "Технологичный гибридный внедорожник.", "2025", "Гибридная установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["BYD Seal", "electric", "Электрический спортивный седан.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Rivian",
logo: "https://cdn.simpleicons.org/rivian",
models: makeModels([
["Rivian R1T", "electric", "Электрический внедорожный пикап.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Rivian R1S", "electric", "Электрический внедорожник.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Lucid",
logo: "https://cdn.simpleicons.org/lucid",
models: makeModels([
["Lucid Air", "electric", "Премиальный электрический седан.", "2025", "Электрическая установка", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"],
["Lucid Gravity", "electric", "Электрический премиальный SUV.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Geely",
logo: "https://cdn.simpleicons.org/geely",
models: makeModels([
["Geely Monjaro", "suv", "Премиальный семейный кроссовер.", "2025", "2.0 л Turbo", "238 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Geely Preface", "sedan", "Современный бизнес-седан.", "2025", "2.0 л Turbo", "Зависит от версии", "Передний", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Chery",
logo: "https://cdn.simpleicons.org/chery",
models: makeModels([
["Chery Tiggo 9", "suv", "Большой семейный кроссовер.", "2025", "2.0 л Turbo", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"],
["Chery Arrizo 8", "sedan", "Современный бизнес-седан.", "2025", "Зависит от версии", "Зависит от версии", "Передний", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Haval",
logo: "https://cdn.simpleicons.org/haval",
models: makeModels([
["Haval H9", "suv", "Большой рамный внедорожник.", "2025", "2.0 л Turbo", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Haval Dargo", "suv", "Кроссовер с внедорожным дизайном.", "2025", "2.0 л Turbo", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Mitsubishi",
logo: "https://cdn.simpleicons.org/mitsubishi",
models: makeModels([
["Mitsubishi Pajero Sport", "suv", "Рамный внедорожник.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Mitsubishi Outlander", "suv", "Семейный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Volvo",
logo: "https://cdn.simpleicons.org/volvo",
models: makeModels([
["Volvo XC90", "suv", "Большой премиальный семейный SUV.", "2025", "Гибридная установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Volvo EX90", "electric", "Электрический флагманский SUV.", "2025", "Электрическая установка", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Jaguar",
logo: "https://cdn.simpleicons.org/jaguar",
models: makeModels([
["Jaguar F-Type", "sport", "Британский спортивный автомобиль.", "2024", "V8 5.0 л", "Зависит от версии", "Задний / полный", "Зависит от версии", "Зависит от версии"],
["Jaguar F-Pace", "suv", "Спортивный премиальный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Land Rover",
logo: "https://cdn.simpleicons.org/landrover",
models: makeModels([
["Range Rover", "suv", "Роскошный внедорожник.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"],
["Defender", "suv", "Внедорожник для сложных маршрутов.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Alfa Romeo",
logo: "https://cdn.simpleicons.org/alfaromeo",
models: makeModels([
["Alfa Romeo Giulia Quadrifoglio", "sport", "Итальянский спортивный седан.", "2025", "V6 2.9 л Twin-Turbo", "520 л.с.", "Задний", "3,9 с", "308 км/ч"],
["Alfa Romeo Stelvio", "suv", "Спортивный итальянский кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Renault",
logo: "https://cdn.simpleicons.org/renault",
models: makeModels([
["Renault Rafale", "suv", "Современный кроссовер-купе.", "2025", "Гибридная установка", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"],
["Renault Megane E-Tech", "electric", "Электрический компактный автомобиль.", "2025", "Электрическая установка", "Зависит от версии", "Передний", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Peugeot",
logo: "https://cdn.simpleicons.org/peugeot",
models: makeModels([
["Peugeot 408", "sedan", "Современный автомобиль с кузовом фастбек.", "2025", "Зависит от версии", "Зависит от версии", "Передний", "Зависит от версии", "Зависит от версии"],
["Peugeot 5008", "suv", "Большой семейный кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Передний", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Škoda",
logo: "https://cdn.simpleicons.org/skoda",
models: makeModels([
["Škoda Superb", "sedan", "Большой семейный автомобиль.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"],
["Škoda Kodiaq", "suv", "Семейный семиместный SUV.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "MINI",
logo: "https://cdn.simpleicons.org/mini",
models: makeModels([
["MINI Cooper S", "sport", "Компактный спортивный хэтчбек.", "2025", "2.0 л Turbo", "204 л.с.", "Передний", "6,6 с", "240 км/ч"],
["MINI Countryman", "suv", "Компактный городской кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
},
{
name: "Suzuki",
logo: "https://cdn.simpleicons.org/suzuki",
models: makeModels([
["Suzuki Jimny", "suv", "Компактный рамный внедорожник.", "2025", "1.5 л", "102 л.с.", "Полный", "Зависит от версии", "Зависит от версии"],
["Suzuki Vitara", "suv", "Компактный городской кроссовер.", "2025", "Зависит от версии", "Зависит от версии", "Передний / полный", "Зависит от версии", "Зависит от версии"]
])
}
];

const brandGrid = document.getElementById("brandGrid");
const modelsGrid = document.getElementById("modelsGrid");
const brandsSection = document.getElementById("brandsSection");
const modelsSection = document.getElementById("modelsSection");
const brandSearch = document.getElementById("brandSearch");
const modelSearch = document.getElementById("modelSearch");
const modelsTitle = document.getElementById("modelsTitle");
const backButton = document.getElementById("backButton");
const modal = document.getElementById("carModal");
const modalContent = modal.querySelector(".modal-content");
const modalTitle = document.getElementById("modalTitle");
const modalDescription = document.getElementById("modalDescription");
const specList = document.getElementById("specList");
const closeModalButton = document.getElementById("closeModal");

let selectedBrand = null;
let previousFocus = null;
let previousOverflow = "";

function normalizeText(value) {
return String(value ?? "")
.trim()
.toLocaleLowerCase("ru")
.replace(/\s+/g, " ");
}

function createEmptyMessage(text) {
const message = document.createElement("div");
message.className = "empty-message";
message.textContent = text;
return message;
}

function createBrandFallback(name) {
const fallback = document.createElement("div");
fallback.className = "brand-fallback";
fallback.textContent = name
.replace(/[^a-zа-яё0-9]/gi, "")
.slice(0, 2)
.toUpperCase();
fallback.setAttribute("aria-label", name);
return fallback;
}

function createImage(src, alt, className) {
const image = document.createElement("img");
image.className = className;
image.alt = alt;
image.loading = "lazy";
image.decoding = "async";
image.src = src;
return image;
}

function renderBrands(searchText = "") {
const query = normalizeText(searchText);
const filteredBrands = brands.filter(brand =>
normalizeText(brand.name).includes(query)
);

brandGrid.replaceChildren();

if (filteredBrands.length === 0) {
brandGrid.appendChild(createEmptyMessage("Бренды не найдены."));
return;
}

const fragment = document.createDocumentFragment();

filteredBrands.forEach(brand => {
const card = document.createElement("button");
card.type = "button";
card.className = "brand-card";
card.setAttribute("aria-label", `Открыть ${brand.name}`);

const image = createImage(brand.logo, `Логотип ${brand.name}`, "brand-logo");
image.addEventListener("error", () => {
if (image.parentNode) {
image.replaceWith(createBrandFallback(brand.name));
}
}, { once: true });

const name = document.createElement("span");
name.className = "brand-name";
name.textContent = brand.name;

card.append(image, name);
card.addEventListener("click", () => openBrand(brand));
fragment.appendChild(card);
});

brandGrid.appendChild(fragment);
}

function openBrand(brand) {
if (!brand || !Array.isArray(brand.models)) return;

selectedBrand = brand;
brandsSection.style.display = "none";
modelsSection.style.display = "block";
modelsTitle.textContent = brand.name;
modelSearch.value = "";
renderModels();

window.scrollTo({ top: 0, behavior: "smooth" });
modelSearch.focus({ preventScroll: true });
}

function renderModels() {
if (!selectedBrand) return;

const query = normalizeText(modelSearch.value);
const filteredModels = selectedBrand.models.filter(car =>
normalizeText(car.name).includes(query) ||
normalizeText(car.description).includes(query)
);

modelsGrid.replaceChildren();

if (filteredModels.length === 0) {
modelsGrid.appendChild(createEmptyMessage("Модели не найдены."));
return;
}

const fragment = document.createDocumentFragment();

filteredModels.forEach(car => {
const card = document.createElement("article");
card.className = "car-card";

const image = createImage(
carImages[car.type] || carImages.sedan,
`Иллюстративное изображение автомобиля ${car.name}`,
"car-image"
);

image.addEventListener("error", () => {
if (!image.parentNode) return;
const fallback = document.createElement("div");
fallback.className = "car-image-fallback";
fallback.textContent = "AUTO";
image.replaceWith(fallback);
}, { once: true });

const info = document.createElement("div");
info.className = "car-info";

const title = document.createElement("h3");
title.textContent = car.name;

const description = document.createElement("p");
description.textContent = car.description || "Описание отсутствует.";

const button = document.createElement("button");
button.type = "button";
button.className = "details-button";
button.textContent = "Характеристики";
button.setAttribute("aria-label", `Характеристики автомобиля ${car.name}`);
button.addEventListener("click", () => openCarModal(car));

info.append(title, description, button);
card.append(image, info);
fragment.appendChild(card);
});

modelsGrid.appendChild(fragment);
}

function openCarModal(car) {
if (!car) return;

previousFocus = document.activeElement;
previousOverflow = document.body.style.overflow;

modalTitle.textContent = car.name;
modalDescription.textContent = car.description || "Описание отсутствует.";

const specs = [
["Год выпуска", car.year],
["Двигатель", car.engine],
["Мощность", car.power],
["Привод", car.drive],
["Разгон 0–100 км/ч", car.acceleration],
["Максимальная скорость", car.speed]
];

specList.replaceChildren();
const fragment = document.createDocumentFragment();

specs.forEach(([label, value]) => {
const item = document.createElement("div");
item.className = "spec-item";

const name = document.createElement("span");
name.textContent = label;

const result = document.createElement("strong");
result.textContent = value || "Нет данных";

item.append(name, result);
fragment.appendChild(item);
});

specList.appendChild(fragment);
modal.classList.add("open");
modal.setAttribute("aria-hidden", "false");
document.body.style.overflow = "hidden";
closeModalButton.focus();
}

function closeModal() {
if (!modal.classList.contains("open")) return;

modal.classList.remove("open");
modal.setAttribute("aria-hidden", "true");
document.body.style.overflow = previousOverflow;

if (previousFocus && typeof previousFocus.focus === "function" && document.contains(previousFocus)) {
previousFocus.focus();
}
previousFocus = null;
}

function handleModalKeyboard(event) {
if (!modal.classList.contains("open")) return;

if (event.key === "Escape") {
event.preventDefault();
closeModal();
return;
}

if (event.key !== "Tab") return;

const focusable = modalContent.querySelectorAll(
'button:not([disabled]), a[href], input:not([disabled]), select:not([disabled]), textarea:not([disabled]), [tabindex]:not([tabindex="-1"])'
);

if (focusable.length === 0) {
event.preventDefault();
closeModalButton.focus();
return;
}

const first = focusable[0];
const last = focusable[focusable.length - 1];

if (event.shiftKey && document.activeElement === first) {
event.preventDefault();
last.focus();
} else if (!event.shiftKey && document.activeElement === last) {
event.preventDefault();
first.focus();
}
}

function showBrands() {
if (modal.classList.contains("open")) closeModal();

selectedBrand = null;
modelsSection.style.display = "none";
brandsSection.style.display = "block";
modelSearch.value = "";

window.scrollTo({ top: 0, behavior: "smooth" });
brandSearch.focus({ preventScroll: true });
}

brandSearch.addEventListener("input", () => renderBrands(brandSearch.value));
modelSearch.addEventListener("input", renderModels);
backButton.addEventListener("click", showBrands);
closeModalButton.addEventListener("click", closeModal);

modal.addEventListener("click", event => {
if (event.target === modal) closeModal();
});

document.addEventListener("keydown", handleModalKeyboard);

renderBrands();
</script>

</body>
</html>
