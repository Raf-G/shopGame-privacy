# shopGame-privacy

Публичный хостинг правовых документов игры **«Dopamine Market»**.

- `index.html` — политика конфиденциальности, статическая страница под дизайн
  игры (фиолетовая палитра, карточная вёрстка). Публикуется через GitHub Pages
  по адресу <https://raf-g.github.io/shopGame-privacy/>.
- `.nojekyll` — отключает Jekyll, страница отдаётся как есть.

Исходный текст политики ведётся в приватном репозитории игры
(`docs/legal/privacy-policy.md`); сюда попадает свёрстанная копия.

## Публикация

Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
branch **main** / **/ (root)**. Деплой идёт автоматически при push в `main`.
