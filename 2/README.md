# ML-2: Логістична регресія та федеративне навчання

Практичне завдання 2 з курсу Machine Learning. Виконав: Фенин Ю.М., група ФеІ-42.

## Вміст

- `ML2_Logistic_Regression_FL.ipynb` — ноутбук з кодом, графіками, висновками та відповідями на теоретичні питання
- `Dry_Bean_Dataset.xlsx` — оригінальний Dry Bean Dataset з Kaggle (13 611 зерен, 7 класів, 16 ознак)

## Датасет

Kaggle: https://www.kaggle.com/datasets/muratkokludataset/dry-bean-dataset

Koklu, M., Ozkan, I.A. (2020). Multiclass Classification of Dry Beans Using Computer Vision and Machine Learning Techniques. Computers and Electronics in Agriculture, 174, 105507. https://doi.org/10.1016/j.compag.2020.105507

## Що зроблено

1. EDA, відбір ознак (ANOVA F + кореляції, лише на FL Train Pool), стратифіковане розбиття Global Test / Global Validation / FL Train Pool
2. Федеративне масштабування: клієнти передають лише (n_k, μ_k, σ²_k), сервер агрегує
3. Softmax-регресія на numpy (стабільний softmax, крос-ентропія + Ridge, векторизовані градієнти, mini-batch GD), чисельна перевірка градієнта
4. Централізований baseline: підбір lr, batch, λ на Validation; accuracy, macro-F1, balanced accuracy, log-loss, confusion matrix на Test
5. Розподіл між клієнтами: IID та Non-IID (Діріхле α = 5, 1, 0.3, 0.1), таблиці й теплові карти
6. FedAvg (класи Client / Server, зважена агрегація), порівняння локальних / глобальної / централізованої моделей
7. Експеримент 1 (α), Експеримент 2 (E = 1, 5, 10, client drift), зважена vs проста агрегація
8. Опційні: Експеримент А (K = 3, 5, 10) і Експеримент Б (персоналізація)
9. Два завдання з лекції: ділення на нуль при p = 1, доведення Odds Ratio = e^w
10. Відповіді на 17 теоретичних питань, загальний висновок

## Запуск

Покладіть `Dry_Bean_Dataset.xlsx` в одну папку з ноутбуком.

```
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
jupyter notebook ML2_Logistic_Regression_FL.ipynb
```

Повне виконання ноутбука займає ~5–7 хвилин (експерименти повторюються для 3 seed).
