# ДЗ №3. Классификация месторождений нефти и газа

**Курс:** Классическое МО. ЯП 2026

## Задача
По 19 признакам месторождения определить, где оно находится:
- `0` — OFFSHORE (море)
- `1` — ONSHORE (суша)
- `2` — ONSHORE-OFFSHORE (смешанное)

**Метрика:** F1-score (weighted).

## Что сделано
- EDA: разобрал типы признаков, пропуски, дисбаланс классов (70% / 28% / 2%).
- Предобработка: медиана для числовых, `'UNKNOWN'` для категориальных, `StandardScaler`, `OneHotEncoder`. Всё в `Pipeline`, чтобы не было утечек.
- Feature engineering: `net_to_gross`, логарифмы числовых признаков, флаг наличия координат.
- Сравнил 6 моделей: LogReg, LogReg_balanced, LogReg_w10, RandomForest, RandomForest_balanced, GradientBoosting.
- Лучшая модель — `LogReg` с ручным `class_weight={2: 10}` и `C = 200` (подобрано через `GridSearchCV`).
- Отбор признаков (`SelectKBest`) проверил — он ухудшает результат, оставил все признаки.

## Результат
- CV F1 (5 фолдов): **0.8746**
- Hold-out F1: **0.8645**
- Публичный лидерборд Kaggle: **0.88675**

## Файлы
- `oil-gas-field-classification-challenge.ipynb` — ноутбук с решением
- `submission.csv` — предсказания для Kaggle
- `leaderboard.png` — скриншот результата
