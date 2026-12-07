Основное требование к программе

1. Прочитать данные из файла data.json.
2. Обработать данные в соответствии с заданием.
3. Записать результат в файл result.json.


Пример задания

Написать программу, которая:
1. Считает количество заказов по каждому статусу.
2. Находит статус с наибольшей общей суммой заказов.
3. Находит клиента с наибольшей суммой заказов.
4. Считает общую сумму всех доставленных заказов.
5. Записывает результат в файл result.json.


Пример входного файла

[
    {
        "order_id": 1,
        "customer": "Иванов",
        "status": "Доставлен",
        "total": 5000
    },
    {
        "order_id": 2,
        "customer": "Петров",
        "status": "В пути",
        "total": 3000
    },
    {
        "order_id": 3,
        "customer": "Сидоров",
        "status": "Доставлен",
        "total": 7000
    },
    {
        "order_id": 4,
        "customer": "Кузнецов",
        "status": "Отменен",
        "total": 2000
    }
]

Пример ожидаемого результата

{
    "status_counts": {
        "Доставлен": 2,
        "В пути": 1,
        "Отменен": 1
    },
    "top_status_by_revenue": "Доставлен",
    "top_customer": {
        "customer": "Сидоров",
        "total": 7000
    },
    "delivered_total": 12000
}

Файловая структура

exam_project/

├── main.py

├── data.json

├── result.json

└── README.md


Распределение баллов

https://docs.google.com/spreadsheets/d/1B3aE2Io7G2Re-sNGokhP4EgoQ6cpWZkJC37GUFGPJ1g/edit?usp=drivesdk


