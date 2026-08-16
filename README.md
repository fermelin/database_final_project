# Решения задач по базам данных

## Задача 1.1

### Условие

Найдите производителей (maker) и модели всех мотоциклов, которые имеют мощность более 150 лошадиных сил, стоят менее 20 тысяч долларов и являются спортивными (тип Sport). Также отсортируйте результаты по мощности в порядке убывания.

### Решение

```sql
SELECT
    v.maker,
    m.model
FROM Motorcycle m
JOIN Vehicle v ON v.model = m.model
WHERE m.horsepower > 150
  AND m.price < 20000
  AND m.type = 'Sport'
ORDER BY m.horsepower DESC;
```

![Решение задача 1.1](assets/image1_1.png)

## Задача 1.2

### Условие

Найти информацию о производителях и моделях различных типов транспортных средств (автомобили, мотоциклы и велосипеды), которые соответствуют заданным критериям.

### Решение

```sql
SELECT v.maker, c.model, c.horsepower, c.engine_capacity, 'Car' AS vehicle_type
FROM Car c
JOIN Vehicle v ON c.model = v.model
WHERE c.horsepower > 150
  AND c.engine_capacity < 3
  AND c.price < 35000

UNION ALL

SELECT v.maker, m.model, m.horsepower, m.engine_capacity, 'Motorcycle'
FROM Motorcycle m
JOIN Vehicle v ON m.model = v.model
WHERE m.horsepower > 150
  AND m.engine_capacity < 1.5
  AND m.price < 20000

UNION ALL

SELECT v.maker, b.model, NULL, NULL, 'Bicycle'
FROM Bicycle b
JOIN Vehicle v ON b.model = v.model
WHERE b.gear_count > 18
  AND b.price < 4000

ORDER BY horsepower DESC;
```

![Решение задача 1.2](assets/image1_2.png)

## Задача 2.1

### Условие

Определить, какие автомобили из каждого класса имеют наименьшую среднюю позицию в гонках, и вывести информацию о каждом таком автомобиле для данного класса, включая его класс, среднюю позицию и количество гонок, в которых он участвовал. Также отсортировать результаты по средней позиции.

### Решение

```sql
WITH car_stats AS (
    SELECT
        c.name AS car_name,
        c.class AS car_class,
        AVG(r.position) AS average_position,
        COUNT(*) AS race_count
    FROM Cars c
    JOIN Results r ON r.car = c.name
    GROUP BY c.name, c.class
),
ranked_cars AS (
    SELECT
        car_name,
        car_class,
        average_position,
        race_count,
        DENSE_RANK() OVER (
            PARTITION BY car_class
            ORDER BY average_position
        ) AS position_rank
    FROM car_stats
)
SELECT
    car_name,
    car_class,
    average_position,
    race_count
FROM ranked_cars
WHERE position_rank = 1
ORDER BY average_position;
```

![Решение задача 2.1](assets/image2_1.png)

## Задача 2.2

### Условие

Определить автомобиль, который имеет наименьшую среднюю позицию в гонках среди всех автомобилей, и вывести информацию об этом автомобиле, включая его класс, среднюю позицию, количество гонок, в которых он участвовал, и страну производства класса автомобиля. Если несколько автомобилей имеют одинаковую наименьшую среднюю позицию, выбрать один из них по алфавиту (по имени автомобиля).

### Решение

```sql
SELECT
    c.name AS car_name,
    c.class AS car_class,
    AVG(r.position) AS average_position,
    COUNT(*) AS race_count,
    cl.country AS car_country
FROM Cars c
JOIN Results r ON r.car = c.name
JOIN Classes cl ON cl.class = c.class
GROUP BY c.name, c.class, cl.country
ORDER BY average_position, car_name
LIMIT 1;
```

![Решение задача 2.2](assets/image2_2.png)

## Задача 2.3

### Условие

Определить классы автомобилей, которые имеют наименьшую среднюю позицию в гонках, и вывести информацию о каждом автомобиле из этих классов, включая его имя, среднюю позицию, количество гонок, в которых он участвовал, страну производства класса автомобиля, а также общее количество гонок, в которых участвовали автомобили этих классов. Если несколько классов имеют одинаковую среднюю позицию, выбрать все из них.

### Решение

```sql
WITH class_stats AS (
    SELECT
        c.class AS car_class,
        AVG(r.position) AS class_average_position,
        COUNT(*) AS total_races
    FROM Cars c
    JOIN Results r ON r.car = c.name
    GROUP BY c.class
),
best_classes AS (
    SELECT car_class, total_races
    FROM class_stats
    WHERE class_average_position = (
        SELECT MIN(class_average_position)
        FROM class_stats
    )
),
car_stats AS (
    SELECT
        c.name AS car_name,
        c.class AS car_class,
        AVG(r.position) AS average_position,
        COUNT(*) AS race_count
    FROM Cars c
    JOIN Results r ON r.car = c.name
    GROUP BY c.name, c.class
)
SELECT
    cs.car_name,
    cs.car_class,
    cs.average_position,
    cs.race_count,
    cl.country AS car_country,
    bc.total_races
FROM car_stats cs
JOIN best_classes bc ON bc.car_class = cs.car_class
JOIN Classes cl ON cl.class = cs.car_class
ORDER BY cs.average_position, cs.car_name;
```

![Решение задача 2.3](assets/image2_3.png)

## Задача 2.4

### Условие

Определить, какие автомобили имеют среднюю позицию лучше (меньше) средней позиции всех автомобилей в своем классе (то есть автомобилей в классе должно быть минимум два, чтобы выбрать один из них). Вывести информацию об этих автомобилях, включая их имя, класс, среднюю позицию, количество гонок, в которых они участвовали, и страну производства класса автомобиля. Также отсортировать результаты по классу и затем по средней позиции в порядке возрастания.

### Решение

```sql
WITH car_stats AS (
    SELECT
        c.name AS car_name,
        c.class AS car_class,
        AVG(r.position) AS average_position,
        COUNT(*) AS race_count
    FROM Cars c
    JOIN Results r ON r.car = c.name
    GROUP BY c.name, c.class
),
class_stats AS (
    SELECT
        car_class,
        AVG(average_position) AS class_average_position,
        COUNT(*) AS car_count
    FROM car_stats
    GROUP BY car_class
    HAVING COUNT(*) >= 2
)
SELECT
    cs.car_name,
    cs.car_class,
    cs.average_position,
    cs.race_count,
    cl.country AS car_country
FROM car_stats cs
JOIN class_stats cls ON cls.car_class = cs.car_class
JOIN Classes cl ON cl.class = cs.car_class
WHERE cs.average_position < cls.class_average_position
ORDER BY cs.car_class, cs.average_position;
```

![Решение задача 2.4](assets/image2_4.png)
