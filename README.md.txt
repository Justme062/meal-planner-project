# Meal Planner — Умный слой для планирования питания
Алгоритмы подбора рецептов, расчёта КБЖУ, генерации дневного и недельного плана питания и формирования списка покупок.

Этот репозиторий содержит полностью реализованный и протестированный "умный слой" системы планирования питания.  
Он предназначен для интеграции с бэкендом и фронтендом и может быть использован как автономный модуль бизнес-логики.

---

## 📁 Структура проекта

meal-planner-project/
│
├── algorithms/ # Умный слой: все алгоритмы
│ ├── nutrition.py # КБЖУ, целевые калории, единицы измерения
│ ├── filter_recipes.py # Фильтр рецептов (A3)
│ ├── build_plan.py # Дневной и недельный план питания (A4)
│ ├── shopping_list.py # Список покупок (A5)
│ ├── update_kcal_target.py # Пересчёт целевых калорий по профилю
│ └── init.py
│
├── db/
│ ├── meal_planner_clean.db # Маленькая демо-БД (~50 рецептов)
│ └── schema.sql # Полная схема базы данных
│
├── tests/ # Автоматические тесты (pytest)
│ ├── test_nutrition.py
│ ├── test_filter_recipes.py
│ ├── test_build_plan.py
│ └── test_shopping_list.py
│
├── docs/ # (опционально) Документация
│ ├── api_contract.md
│ ├── db_schema.md
│ └── frontend_notes.md
│
└── report.pdf # Отчёт / документация (если есть)


---

## 🧠 Основной функционал

### 1. Nutrition (`algorithms/nutrition.py`)
- compute_user_kcal_target(profile: dict) → float  
- get_recipe_nutrition(conn, recipe_id: int) → dict  
- quantity_to_grams(quantity, unit)  
- connect(db_path)

---

### 2. Фильтр рецептов — `filter_recipes.py`

filter_recipes(
conn,
text_query=None,
include_products=None,
exclude_products=None,
include_tags=None,
exclude_tags=None,
tag_types=None,
cook_time_min=None,
cook_time_max=None,
exclude_allergen_ids=None,
only_public=True,
limit=20,
)


Поддерживает поиск, фильтры по продуктам, тегам, типам тегов, аллергенам, времени готовки.

---

### 3. Планировщик питания — `build_plan.py`

- build_day_plan(...) → plan_id  
- build_week_plan(...) → list of plan_id  

Планировщик:
- подбирает рецепты,
- подбирает порции,
- попадает в коридор калорийности,
- учитывает аллергию, диету, pantry и время готовки.

---

### 4. Список покупок — `shopping_list.py`

- build_shopping_list_for_plan(conn, plan_id, user_id=None)

Возвращает структуру:

{
product_id: {
"product_name": ...,
"unit": ...,
"total_qty": ...,
"have_qty": ...,
"need_to_buy": ...
}
}


---

## 🔌 Интеграция с бэкендом

Рекомендуемые HTTP-эндпоинты:

- GET  /recipes/search  
- POST /plan/day  
- POST /plan/week  
- GET  /shopping-list  

Полный контракт в docs/api_contract.md или в report.pdf.

---

## 🎨 Интеграция с фронтендом

Фронтенд получает данные только через HTTP:

- список рецептов,
- структуру дневного/недельного плана,
- список покупок.

---

## 🧪 Тесты

Запуск всех тестов:

python -m pytest -q


Тестируется:
- Nutrition,
- Filter recipes,
- Build plan,
- Shopping list.

---

## 📄 Лицензия
MIT (или любая по выбору).

---

## ✨ Контакты
Если потребуется помощь при интеграции — буду рада ответить.