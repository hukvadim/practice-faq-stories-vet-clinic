# AGENTS.md — Сторіс з відповідями на питання для ветклініки

Завдання DevGuide: https://devguide.com.ua/practice/faq-stories-vet-clinic · starter v1.0.0 · категорія: social

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- ten-stories: У кожній сторіс коротке запитання та відповідь про звернення до лікаря.
- no-treatment: Немає діагнозів, дозувань, самостійного лікування чи гарантій.
- referral: Невідкладні випадки спрямовують до ветеринарної допомоги, не до рекламної акції.
- readability: Текст і застереження легко читати на телефоні.
- price: Ціна консультації 400 грн є лише на останній сторіс.
- source-review: Джерела й статус лікарського погодження вказані чесно; публікація не виконується.

Паспорт: `task.slug` = `faq-stories-vet-clinic`, `task.version` = `1.0.0`.
