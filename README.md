# Вечір у кадрі

Україномовний сервіс для вибору фільму. Вкажи настрій, час, компанію й вікову категорію або вибери одну з шести готових добірок. Сторінка покаже дві стрічки з короткими описами та посиланнями на JustWatch.

[GitHub Pages](https://cherr1ks.github.io/vechir-u-kadri/) · [Netlify](https://incandescent-lokum-8bd025.netlify.app/)

## Локальний запуск

Відкрий папку у VS Code і запусти `index.html` через Live Server. Можна також у корені проєкту виконати `python -m http.server 8000 --bind 127.0.0.1` й відкрити http://127.0.0.1:8000/.

Готовий CSS збережено в репозиторії. Після зміни класів Tailwind виконай `npm install`, потім `npm run build`.

## Структура

- `index.html` містить семантичну HTML5-розмітку лендингу.
- `tailwind.input.css` визначає тему Tailwind CSS 4, а `custom-styles.css` оформлює медіаблоки та шрифти.
- `navigation.js` відповідає за мобільне меню й готові добірки.
- `quiz.js` містить локальний каталог і логіку підбору.
- `weather.js` завантажує погоду для фіксованих координат Львова.
- `assets/` містить зображення, піктограми, шрифти та їхні ліцензії.

## Зовнішні сервіси

Для відтворення [Big Buck Bunny від Blender](https://www.youtube.com/watch?v=aqz-KE-bpKQ), Google Maps та [погоди від Open-Meteo](https://open-meteo.com/) потрібен інтернет. Відповіді анкети обробляються в браузері.

