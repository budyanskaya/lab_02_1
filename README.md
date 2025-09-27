# Лабораторная работа 2.1 Создание и использование пользовательских функций. Работа с рекурсивными функциями
## Цель работы
Научиться работать с функциями и подпрограммами в Python, а также исследовать их преимущества, особенности применения и возможные недостатки. Закрепить навыки создания, вызова и применения различных видов функций, включая глобальные, локальные, рекурсивные и анонимные.
## № 2.1.1 Определите значение .. где sgn - сигнум-функция, а x и y - вещественные числа: ..
```
def sgn(x):
    """Вернуть результат сигнум-функции.

    Параметры:
        - x (float): аргумент x.

    Результат:
        float: значение функции.
    """
    if x > 0:
        return 1
    elif x < 0:
        return -1
    else:
        return 0

x = float(input("Введите x: "))
y = float(input("Введите y: "))

z = (sgn(x) + y**2) / (sgn(y) - abs(x)**0.5)

print("Ответ:", round(z, 2))
```
Вывод:

<img width="537" height="406" alt="image" src="https://github.com/user-attachments/assets/b27117d0-f325-4545-9657-189ebcc4b909" />

## № 2.1.2 Дан список температурных изменений в течение дня (целые числа). Известно, что измеряющее устройство иногда сбоит и записывает отсутствие температуры (значение None ). Выведите среднюю температуру за наблюдаемый промежуток времени, предварительно очистив список от неопределенных значений. Гарантируется, что хотя бы одно определенное значение в списке есть.
```
def avg(data):
    return sum(data) / len(data)

def cleared_data(data):
    return [x for x in data if x is not None]

n = int(input("Кол-во измерений: "))

data = []
for i in range(n):
    value = input(f"Измерение {i+1}-е: ")
    if value == '-':
        data.append(None)
    else:
        data.append(int(value))

cleaned = cleared_data(data)

average_temp = avg(cleaned)

print(f"Средняя температура: {average_temp:.2f}")
```
Вывод:

<img width="481" height="592" alt="image" src="https://github.com/user-attachments/assets/14fecaa8-7056-4b2b-922d-7fd80cbf52c1" />

## № 2.1.3 Выведите все счастливые номера билетов в диапазоне от a до b (положительные целые числа, a<b), если известно, что счастливым считается номер, у которого количество четных цифр равно количеству нечетных.
```
def is_lucky(num):
    even_count = 0  # счетчик четных цифр
    odd_count = 0   # счетчик нечетных цифр
    
    for digit in str(num):
        digit_int = int(digit)
        if digit_int % 2 == 0:
            even_count += 1
        else:
            odd_count += 1
    
    return even_count == odd_count

def lucky_numbers(a, b):
   
    lucky_list = []
    for num in range(a, b + 1):
        if is_lucky(num):
            lucky_list.append(num)
    return lucky_list

a = int(input("Первый номер билета: "))
b = int(input("Последний номер билета: "))

result = lucky_numbers(a, b)

print(" ".join(map(str, result)))
```
Вывод:

<img width="472" height="592" alt="image" src="https://github.com/user-attachments/assets/04e0467d-2ee8-45ba-a419-2d5b1376d4dc" />

## № 2.1.4 Дата характеризуется тремя натуральными числами: день, месяц и год. Учитывая, что год может быть високосным, реализуйте две функции, которые определяют вчерашнюю и завтрашнюю дату.
```
def is_leap(year):

    return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)


def days(month, year):

    if month in [1, 3, 5, 7, 8, 10, 12]:
        return 31
    elif month in [4, 6, 9, 11]:
        return 30
    elif month == 2:
        return 29 if is_leap(year) else 28
    else:
        return 0  # на случай некорректного месяца


def previous_date(day, month, year):

    if day > 1:
        return (day - 1, month, year)
    else:
        if month > 1:
            prev_month = month - 1
            prev_day = days(prev_month, year)
            return (prev_day, prev_month, year)
        else:
            # Переход к предыдущему году
            prev_year = year - 1
            return (31, 12, prev_year)


def next_date(day, month, year):

    days_in_month = days(month, year)
    
    if day < days_in_month:
        return (day + 1, month, year)
    else:
        if month < 12:
            return (1, month + 1, year)
        else:
            # Переход к следующему году
            return (1, 1, year + 1)

day, month, year = map(int, input("День, месяц, год через пробел: ").split())

prev_day, prev_month, prev_year = previous_date(day, month, year)
next_day, next_month, next_year = next_date(day, month, year)

print(f"Предыдущий день: {prev_day:02d}/{prev_month:02d}/{prev_year}")
print(f"Следующий день: {next_day:02d}/{next_month:02d}/{next_year}")
```
Вывод:

<img width="703" height="231" alt="image" src="https://github.com/user-attachments/assets/90925f67-2486-45a4-a618-238890141341" />

## № 2.1.5 В задаче № 3.1.4 замените функции получения вчерашней и завтрашней даты на одну: def another_date(day, month, year, delta=1): pass где delta - ключевой параметр, определяющий сколько дней необходимо добавить или вычесть (если аргумент отрицательный) из переданной даты. Функции, реализованные в задаче № 5.2.4 сделайте локальными для another_date() , вызывая их внутри необходимое количество раз.
```
def another_date(day, month, year, delta=1):
    
    def is_leap(year):
 
        return (year % 4 == 0 and year % 100 != 0) or (year % 400 == 0)


    def days(month, year):

        if month in [1, 3, 5, 7, 8, 10, 12]:
            return 31
        elif month in [4, 6, 9, 11]:
            return 30
        elif month == 2:
            return 29 if is_leap(year) else 28
        else:
            return 0


    def next_date(day, month, year):
 
        days_in_month = days(month, year)
        
        if day < days_in_month:
            return (day + 1, month, year)
        else:
            if month < 12:
                return (1, month + 1, year)
            else:
                return (1, 1, year + 1)


    def previous_date(day, month, year):

        if day > 1:
            return (day - 1, month, year)
        else:
            if month > 1:
                prev_month = month - 1
                prev_day = days(prev_month, year)
                return (prev_day, prev_month, year)
            else:
                prev_year = year - 1
                return (31, 12, prev_year)

    current_day, current_month, current_year = day, month, year
    
    if delta >= 0:
        # Добавляем дни
        for _ in range(delta):
            current_day, current_month, current_year = next_date(current_day, current_month, current_year)
    else:
        # Вычитаем дни (delta отрицательный)
        for _ in range(abs(delta)):
            current_day, current_month, current_year = previous_date(current_day, current_month, current_year)
    
    return current_day, current_month, current_year


day, month, year = map(int, input("День, месяц, год через пробел: ").split())
delta = int(input("Сдвиг (может быть отрицательным): "))

new_day, new_month, new_year = another_date(day, month, year, delta)

print(f"Новый день: {new_day:02d}/{new_month:02d}/{new_year}")
```
Вывод:

<img width="713" height="207" alt="image" src="https://github.com/user-attachments/assets/69a80d4b-c9bb-4388-9f64-e0e87548193d" />

## № 2.1.6 Дан список из чисел. Определите их НОК (наименьшее общее кратное) и НОД (наибольший общий делитель).
```
def gcd(first, second):
    """Вернуть НОД целых чисел 'first' и 'second'."""
    a = abs(first)
    b = abs(second)
    while b:
        a, b = b, a % b
    return a


def lcm(first, second):
    """Вернуть НОК целых чисел 'first' и 'second'."""
    if first == 0 or second == 0:
        return 0
    return abs(first * second) // gcd(first, second)


def gcd_nums(nums):
    """Вернуть НОД чисел из списка 'nums'.

    Параметры:
        - nums (list): список целых чисел.

    Результат:
        int: НОД всех чисел списка.
    """
    if not nums:
        return 0
    
    result = nums[0]
    for i in range(1, len(nums)):
        result = gcd(result, nums[i])
    return result


def lcm_nums(nums):
    """Вернуть НОК чисел из списка 'nums'.

    Параметры:
        - nums (list): список целых чисел.

    Результат:
        int: НОК всех чисел списка.
    """
    if not nums:
        return 0
    
    result = nums[0]
    for i in range(1, len(nums)):
        result = lcm(result, nums[i])
    return result


# Ввод данных
nums = list(map(int, input("Введите числа через пробел: ").split()))

# Вычисление НОД и НОК
gcd_result = gcd_nums(nums)
lcm_result = lcm_nums(nums)

# Вывод результатов
print(f"НОД = {gcd_result}")
print(f"НОК = {lcm_result}")
```
Вывод:

<img width="483" height="157" alt="image" src="https://github.com/user-attachments/assets/b2f00179-8c48-405b-96cb-aa94f597ef5a" />

## № 2.1.7 Даны n предложений. Определите, сколько из них содержат хотя бы одну цифру.
```
def has_digits(sentence):
    """Проверить, содержит ли предложение хотя бы одну цифру.
    """
    for char in sentence:
        if char.isdigit():
            return True
    return False

def sentences_with_digits_count(sentences):
    """Вернуть количество предложений, содержащих хотя бы одну цифру.
    """
    count = 0
    for sentence in sentences:
        if has_digits(sentence):
            count += 1
    return count

n = int(input("Введите количество предложений: "))

sentences = []
for i in range(n):
    sentence = input(f"Введите предложение №{i+1}:\n")
    sentences.append(sentence)

count = sentences_with_digits_count(sentences)

print(f"Предложений с цифрой = {count}")
```
Вывод:

<img width="452" height="243" alt="image" src="https://github.com/user-attachments/assets/f9b01a8a-d36a-44c2-bf4d-4b2ec6b2c8ea" />

## № 2.1.8 Дана строка s и символ k. Реализуйте функцию, рисующую рамку из символа k вокруг данной строки, например: *************** *Текст в рамке* ***************
```
def print_with_border(string, char):
    """Напечатать строку в рамке из заданного символа.
    """
    border = char * (len(string) + 2)
    print(border)
    print(f"{char}{string}{char}")
    print(border)

s = input("Введите строку: ")
k = input("Введите символ: ")

print_with_border(s, k)
```
Вывод:

<img width="285" height="100" alt="image" src="https://github.com/user-attachments/assets/8e34f1b5-3243-4b65-a05c-381a137e0212" />

## № 2.1.9 Напишите функции для перевода числа (N∈[2;16]):  из 10-й системы счисления в N-ю; из N-й системы счисления в 10-ю.
```

```

## № 2.1.10 Для введенного предложения выведите статистику символ=количество . Регистр букв не учитывается.
```
def sentence_stats(sentence):
    """Вернуть символьную статистику 'sentence'. Регистр не учитывается.
    """
    stats = {}
    # Приводим все символы к нижнему регистру и перебираем
    for char in sentence.lower():
        if char in stats:
            stats[char] += 1
        else:
            stats[char] = 1
    return stats


# Ввод предложения
s = input("Введите предложение: ")

# Получение статистики
result = sentence_stats(s)

# Вывод результата
print(result)
```
Вывод:

<img width="522" height="117" alt="image" src="https://github.com/user-attachments/assets/16838273-0ab1-4939-854d-27177571fd36" />

## № 2.1.11 Используя шифр Цезаря (достаточно только букв русского алфавита, знаки препинания не изменяются), зашифруйте, а затем расшифруйте введенную строку.
```
def ceasar(text, shift):
    """Вернуть измененную строку 'text' со сдвигом 'shift'.

    Параметры:
        - text (str): строка;
        - shift (int): сдвиг.

    Результат:
        str: измененная строка."""
    # Набор кириллических букв (строчные)
    letters = [chr(i) for i in range(ord('а'), ord('я') + 1)]
    
    result = []
    
    for char in text:
        if char.lower() in letters:
            # Определяем индекс буквы в алфавите
            if char.isupper():
                # Для заглавных букв
                index = letters.index(char.lower())
                new_index = (index + shift) % len(letters)
                result.append(letters[new_index].upper())
            else:
                # Для строчных букв
                index = letters.index(char)
                new_index = (index + shift) % len(letters)
                result.append(letters[new_index])
        else:
            # Не буквы оставляем без изменений
            result.append(char)
    
    return ''.join(result)

text = input("Введите предложение: ")
shift = int(input("Введите сдвиг: "))

encoded = ceasar(text, shift)
decoded = ceasar(encoded, -shift)  # сдвиг в обратную сторону для расшифровки

print("Зашифрованная строка:", encoded)
print("Расшифрованная строка:", decoded)
```
Вывод:

<img width="681" height="202" alt="image" src="https://github.com/user-attachments/assets/1d4ece17-e7b6-4ec2-a3d5-7eefd646d888" />

## № 2.1.12 В вагоне-купе имеется некоторое количество купе, в каждом из которых по 4 места. Разработчик хранит информацию о занятости одного купе в виде словаря: {1: 'м', 2: None, 3: None, 4: 'ж'} где: ключ определяет номер места (нечетные номера - нижние места, четные - верхние); значение может быть одно из трех: None , "м" и "ж" , если место не занято, занято мужчиной или женщиной соответственно. Информация о занятости всего вагона хранится как список указанных словарей.
```
data = [
    {1: 'м', 2: 'м', 3: 'м', 4: 'ж'},
    {1: 'ж', 2: 'м', 3: 'ж', 4: 'ж'},
    {1: 'ж', 2: 'ж', 3: 'ж', 4: 'ж'},
    {1: 'м', 2: 'м', 3: 'м', 4: 'м'},
    {1: None, 2: None, 3: None, 4: None},
    {1: 'м', 2: None, 3: None, 4: 'ж'},
    {1: None, 2: None, 3: None, 4: None},
    {1: 'м', 2: 'м', 3: None, 4: 'м'},
    {1: 'ж', 2: None, 3: None, 4: 'ж'}
]


def vacant_compartments(data):
    """Вернуть список полностью свободных купе. Нумерация купе идет с 1.

    Параметры:
        - data (list of dict): данные о занятости мест в вагоне.

    Результат:
        list of int."""
    result = []
    for i, compartment in enumerate(data, 1):
        # Проверяем, что все места в купе свободны (None)
        if all(seat is None for seat in compartment.values()):
            result.append(i)
    return result


def vacant_seats(data, compartments_condition=None, seat_condition=None):
    """Вернуть список свободных мест при соблюдении условий
    'compartments_condition' и 'seat_condition'.
    Нумерация купе и мест идет с 1.

    Параметры:
        - data (list of dict): данные о занятости мест в вагоне;
        - compartments_condition (function):
          функция c 1 параметром (словарь - купе), возвращающая True/False;
        - seat_condition (function):
          функция c 2 параметрами (номер места, значение),
          возвращающая True/False.

    Результат:
        list of tuple: список кортежей вида (номер купе, номер места)."""
    result = []
    for compartment_num, compartment in enumerate(data, 1):
        # Проверяем условие для купе (если задано)
        if compartments_condition is None or compartments_condition(compartment):
            for seat_num, seat_value in compartment.items():
                # Место свободно и удовлетворяет условию для места
                if seat_value is None and (seat_condition is None or seat_condition(seat_num, seat_value)):
                    result.append((compartment_num, seat_num))
    return result


def is_same_sex_and_vacant(compartment, sex):
    """Вернуть True, если в купе 'compartment' есть свободные места,
    а остальные пассажиры только пола 'sex'.

    Параметры:
        - compartment (dict): данные о купе;
        - sex (str): пол ("м" или "ж").

    Результат:
        bool."""
    # Проверяем, что все занятые места заняты пассажирами указанного пола
    occupied_seats = [value for value in compartment.values() if value is not None]
    vacant_seats = [value for value in compartment.values() if value is None]
    
    # Есть свободные места и все занятые места заняты пассажирами нужного пола
    return len(vacant_seats) > 0 and all(s == sex for s in occupied_seats)


# список полностью свободных купе
print(vacant_compartments(data))
# список свободных мест в вагоне
print(vacant_seats(data))
# список свободных нижних мест
print(vacant_seats(data, seat_condition=lambda seat, value: seat % 2 != 0))
# список свободных верхних мест
print(vacant_seats(data, seat_condition=lambda seat, value: seat % 2 == 0))
# список свободных мест в купе с исключительно мужской компанией
print(vacant_seats(data, lambda x: is_same_sex_and_vacant(x, "м")))
# список свободных мест в купе с исключительно женской компанией
print(vacant_seats(data, lambda x: is_same_sex_and_vacant(x, "ж")))

```
Вывод:

<img width="792" height="256" alt="image" src="https://github.com/user-attachments/assets/5297dc5f-26b8-4c16-aa09-f74471994eaf" />

## № 2.1.13 Дан список с результатами голосования на выборах в виде: [1, 3, 2, 2, 2, 5, -1, ...] где номер определяет голос за партию из списка: 1. Партия №1. 2. Партия №2. 3. Партия №3. 4. Партия №4. 5. Партия №5. -1. Испорченный бланк. Подведите итоги выборов, выведя на экран список партий в соответствии с убыванием количества полученных голосов и их процентным соотношением: 1. Партия №2 | 1111 | 58.21% 2. Партия №4 | 999 | 38.14% ...
```
votes = [
    2, 3, -1, 2, 5, 1, 1, 4, 1, 1, 1, 3, 1, 3, 5, -1, 5, 2, 5, 5,
    3, 3, 2, 3, 3, 2, 2, 1, 3, 2, 5, 2, 2, 4, 1, 1, 3, 2, 2, 3, 3,
    3, 1, 4, 2, 1, 4, 2, 3, 3, 3, -1, 5, 3, 1, 4, 5, 1, 1, 3, 3,
    3, -1, 5, 3, 3, 2, 5, 1, 1, 5, -1, 1, 2, 2, 3, -1, 4, 2, 5, 4,
    2, -1, 3, 1, 4, 3, 5, 4, 1, 5, 3, 2, 4, 2, 1, 3, 4, 1, 1, 3, 4
]

parties = {
    1: "Партия №1", 2: "Партия №2", 3: "Партия №3",
    4: "Партия №4", 5: "Партия №5", -1: "Испорчено"
}


def parties_votes(parties, votes):
    """Вернуть информацию о голосах 'votes', отданных за партии 'parties'.
    Испорченные бланки также присутствуют в результате.

    Параметры:
        - parties (dict): информация о партиях (номер голоса: название);
        - votes (list): номера голосов.

    Результат:
        dict: название: кол-во отданных голосов."""
    result = {}
    for vote in votes:
        party_name = parties[vote]
        if party_name in result:
            result[party_name] += 1
        else:
            result[party_name] = 1
    return result


def print_results(votes_for_p):
    """Вывести результаты голосования в формате:

    1. Партия №2 | 1111 | 58.21%
    2. Партия №4 |  999 | 38.14%

    Параметры:
        - votes_for_p (dict): результат функции parties_votes().
    """
    # Общее количество голосов
    total_votes = sum(votes_for_p.values())
    
    # Сортируем партии по убыванию количества голосов
    sorted_parties = sorted(votes_for_p.items(), key=lambda x: x[1], reverse=True)
    
    # Выводим результаты
    for i, (party_name, votes_count) in enumerate(sorted_parties, 1):
        percentage = (votes_count / total_votes) * 100
        # Форматируем вывод: выравниваем числа и проценты
        print(f"{i}. {party_name} | {votes_count:2d} | {percentage:5.2f}%")


print_results(parties_votes(parties, votes))
```
Вывод:

<img width="455" height="171" alt="image" src="https://github.com/user-attachments/assets/033bf29b-2ec4-4450-920f-67022ec3ab01" />

## № 2.1.14 Напишите функцию, которая принимает неограниченное количество числовых аргументов и возвращает кортеж из двух списков: отрицательных значений (отсортирован по убыванию); неотрицательных значений (отсортирован по возрастанию)
```
def split_numbers(*args):
    """Вернуть 2 списка - отрицательных и неотицательных значений.

    Параметры:
        - *args: произвольное количество числовых аргументов.

    Результат:
        - list: отрицательные значения (отсортированы по убыванию);
        - list: неотицательные значения (отсортированы по возрастанию)."""
    negative = []
    non_negative = []
    
    for num in args:
        if num < 0:
            negative.append(num)
        else:
            non_negative.append(num)
    
    # Сортировка отрицательных по убыванию (от -1 до -∞)
    negative.sort(reverse=True)
    # Сортировка неотрицательных по возрастанию (от 0 до ∞)
    non_negative.sort()
    
    return negative, non_negative


print(split_numbers(1, 4, -5, 0, -33))
```
Вывод:

<img width="440" height="92" alt="image" src="https://github.com/user-attachments/assets/cd17fe65-7acb-4e3f-a07b-4937d8ab75ad" />

## № 2.1.15 Валовой внутренний продукт может определяться по расходам: Y=C+I+G+Ex−Im
```
def gdp(c, i, g, ex, im):
    """Вернуть значение ВВП.

    Параметры:
        - c (int): конечное потребление;
        - i (int): валовое накопление капитала;
        - g (int): государственные расходы;
        - ex (int): экспорт;
        - im (int): импорт.

    Результат:
        int: значение ВВП.
    """
    return c + i + g + ex - im


# Ввод данных с клавиатуры
info_dict = {}
info_list = []

info_dict['c'] = int(input("Конечное потребление: "))
info_dict['i'] = int(input("Валовое накопление капитала: "))
info_dict['g'] = int(input("Государственные расходы: "))
info_dict['ex'] = int(input("Экспорт: "))
info_dict['im'] = int(input("Импорт: "))

# Сохраняем значения в список в том же порядке, что и параметры функции
info_list = [info_dict['c'], info_dict['i'], info_dict['g'], info_dict['ex'], info_dict['im']]

# Вычисление ВВП с использованием распаковки аргументов
result_from_list = gdp(*info_list)  # распаковка списка
result_from_dict = gdp(**info_dict)  # распаковка словаря

# Вывод результатов
print(f"ВВП = {result_from_list}")
print(f"ВВП = {result_from_list}")
```
Вывод:

<img width="562" height="311" alt="image" src="https://github.com/user-attachments/assets/ae754185-d7b9-42ad-8354-9ccb5449b57e" />

## № 2.1.16 Составьте две функции для возведения числа в степень: один из вариантов реализуйте в рекурсивном стиле.
```
def pow1(value, power):
    """Вернуть 'value' в степени 'power'. Итеративный алгоритм.

    Параметры:
        - value (int/float): основание степени;
        - power (int): показатель степени.

    Результат:
        int/float: value в степени power.
    """
    result = 1
    for _ in range(power):
        result *= value
    return result


def pow2(value, power):
    """Вернуть 'value' в степени 'power'. Рекурсивный алгоритм.

    Параметры:
        - value (int/float): основание степени;
        - power (int): показатель степени.

    Результат:
        int/float: value в степени power.
    """
    if power == 0:
        return 1
    elif power < 0:
        return 1 / pow2(value, -power)
    else:
        return value * pow2(value, power - 1)


print(pow1(5, 3))
print(pow2(5, 3))
```
Вывод:

<img width="502" height="197" alt="image" src="https://github.com/user-attachments/assets/389dbad9-f7d8-424c-8904-0dd56d59f692" />

## № 2.1.17 Дано натуральное число. Напишите рекурсивные функции для определения: суммы цифр числа; количества цифр в числе.
```
def digits_sum(value):
    """Вернуть сумму цифр числа 'value'. Рекурсивная реализация.

    Параметры:
        - value (int): натуральное число.

    Результат:
        int: сумма цифр числа.
    """
    if value == 0:
        return 0
    else:
        return value % 10 + digits_sum(value // 10)


def digits_count(value):
    """Вернуть количество цифр числа 'value'. Рекурсивная реализация.

    Параметры:
        - value (int): натуральное число.

    Результат:
        int: количество цифр в числе.
    """
    if value == 0:
        return 0
    else:
        return 1 + digits_count(value // 10)


print(digits_sum(12345))
print(digits_count(12345))
```
Вывод:

<img width="495" height="196" alt="image" src="https://github.com/user-attachments/assets/30b5e6f0-1b5b-4881-a286-1e800deda7c5" />

## № 2.1.18 Разработайте рекурсивную функцию, которая вычисляет сумму цифр натурального числа. Например, для числа 12345 сумма будет 1+2+3+4+5 = 15.
```
def sum_digits_rec(number):
    """Вычислить сумму цифр числа 'number' рекурсивно.

    Параметры:
        - number (int): натуральное число.

    Результат:
        - int: сумма цифр числа."""
    if number == 0:
        return 0
    else:
        return number % 10 + sum_digits_rec(number // 10)


print(sum_digits_rec(12345))
print(sum_digits_rec(987))
```
Вывод:

<img width="542" height="200" alt="image" src="https://github.com/user-attachments/assets/7ed58238-0b53-44f5-a481-cfd129279395" />

## № 2.1.19 Напишите рекурсивную функцию для нахождения n-го числа в последовательности Фибоначчи. Последовательность Фибоначчи — это ряд чисел, в котором первые два числа равны 0 и 1, а каждое последующее число равно сумме двух предыдущих.
```
def fibonacci_rec(n):
    """Найти n-ое число Фибоначчи рекурсивно.

    Параметры:
        - n (int): порядковый номер числа в последовательности (начиная с 0).

    Результат:
        - int: n-ое число Фибоначчи."""
    if n == 0:
        return 0
    elif n == 1:
        return 1
    else:
        return fibonacci_rec(n - 1) + fibonacci_rec(n - 2)


print(fibonacci_rec(10))
print(fibonacci_rec(5))
```
Вывод:

<img width="533" height="192" alt="image" src="https://github.com/user-attachments/assets/58745367-bb8f-4ea5-8a85-e47fe0e0be01" />

## № 2.1.20 Создайте рекурсивную функцию, которая переворачивает строку. Например, для строки "hello" результат должен быть "olleh".
```
def reverse_string_rec(s):
    """Перевернуть строку 's' с помощью рекурсии.

    Параметры:
        - s (str): исходная строка.

    Результат:
        - str: перевернутая строка."""
    if len(s) == 0:
        return s
    else:
        return reverse_string_rec(s[1:]) + s[0]


print(reverse_string_rec("hello"))
print(reverse_string_rec("python"))
```
Вывод:

<img width="480" height="197" alt="image" src="https://github.com/user-attachments/assets/803fb609-5bf1-4d50-9447-86465eed89c3" />

## № 2.1.21 Напишите рекурсивную функцию, которая проверяет, является ли строка палиндромом. Палиндром — это строка, которая читается одинаково в обоих направлениях (например, "racecar").
```
def is_palindrome_rec(s):
    """Проверить, является ли строка 's' палиндромом, рекурсивно.

    Параметры:
        - s (str): строка для проверки.

    Результат:
        - bool: True, если строка является палиндромом, иначе False."""
    s = s.lower()
    
    if len(s) <= 1:
        return True
    elif s[0] == s[-1]:
        return is_palindrome_rec(s[1:-1])
    else:
        return False


print(is_palindrome_rec("racecar"))
print(is_palindrome_rec("hello"))
print(is_palindrome_rec("madam"))
```
Вывод:

<img width="433" height="186" alt="image" src="https://github.com/user-attachments/assets/4b4a4b92-5320-4abd-b752-2f5aca1b785e" />

## № 2.1.22 Разработайте рекурсивную функцию для вычисления суммы всех элементов в списке чисел.
```
def sum_list_rec(numbers):
    """Вычислить сумму элементов списка 'numbers' рекурсивно.

    Параметры:
        - numbers (list): список чисел.

    Результат:
        - int, float: сумма всех элементов списка."""
    if len(numbers) == 0:
        return 0
    else:
        return numbers[0] + sum_list_rec(numbers[1:])


my_list = [1, 5, 3, 7, 2, 8]
print(sum_list_rec(my_list))
print(sum_list_rec([]))
```
Вывод:

<img width="431" height="156" alt="image" src="https://github.com/user-attachments/assets/a6d99d64-8e0e-4b19-abee-049e8f3f0c2b" />

## № 2.1.23 Напишите рекурсивную функцию, которая выводит на экран все числа от N до 1.
```
def print_numbers_down_rec(n):
    """Вывести числа от 'n' до 1 в столбик с помощью рекурсии.

    Параметры:
        - n (int): начальное положительное число.

    Результат:
        - None: функция ничего не возвращает, только печатает числа."""
    if n >= 1:
        print(n)
        print_numbers_down_rec(n - 1)


print_numbers_down_rec(5)
```
Вывод:

<img width="625" height="261" alt="image" src="https://github.com/user-attachments/assets/2a1def9c-c972-4ca9-a6c6-4098fd183a72" />

## № 2.1.24 Реализуйте рекурсивную функцию для нахождения наибольшего общего делителя (НОД) двух чисел, используя алгоритм Евклида.
```
def gcd_rec(a, b):
    """Найти наибольший общий делитель (НОД) чисел 'a' и 'b' рекурсивно.

    Параметры:
        - a (int): первое число.
        - b (int): второе число.

    Результат:
        - int: НОД для a и b."""
    if b == 0:
        return abs(a)
    else:
        return gcd_rec(b, a % b)


print(gcd_rec(48, 18))
print(gcd_rec(101, 10))
```
Вывод:

<img width="335" height="147" alt="image" src="https://github.com/user-attachments/assets/f6cb83d4-8129-4093-9bb3-1f16cf8374f1" />

## № 2.1.25 Напишите рекурсивную функцию, которая преобразует десятичное число в его двоичное представление в виде строки.
```
def to_binary_rec(n):
    """Преобразовать десятичное число 'n' в двоичную строку рекурсивно.

    Параметры:
        - n (int): неотрицательное целое число.

    Результат:
        - str: двоичное представление числа 'n'."""
    if n == 0:
        return "0"
    elif n == 1:
        return "1"
    else:
        return to_binary_rec(n // 2) + str(n % 2)


print(to_binary_rec(25))
print(to_binary_rec(7))
print(to_binary_rec(0))
```
Вывод:

<img width="460" height="226" alt="image" src="https://github.com/user-attachments/assets/0e10f6e6-2f94-4d96-aa32-14726513878a" />

## № 2.1.26 Напишите рекурсивную функцию, которая "сплющивает" вложенный список, то есть делает из списка с подсписками один плоский список.
```
def flatten_list_rec(nested_list):
    """Преобразовать вложенный список 'nested_list' в плоский рекурсивно.

    Параметры:
        - nested_list (list): список, который может содержать другие списки.

    Результат:
        - list: плоский список без вложенных списков."""
    result = []
    for item in nested_list:
        if isinstance(item, list):
            # Если элемент - список, рекурсивно "сплющиваем" его
            result.extend(flatten_list_rec(item))
        else:
            # Если элемент не список, добавляем его в результат
            result.append(item)
    return result


my_list = [1, [2, 3], 4, [[5, 6], 7]]
print(flatten_list_rec(my_list))
```
Вывод:

<img width="402" height="157" alt="image" src="https://github.com/user-attachments/assets/e84f1535-0ccd-49ac-b97b-0bac7661c70b" />

## № 2.1.27 Создайте рекурсивную функцию для подсчета количества вхождений определенного элемента в список.
```
def count_occurrences_rec(lst, item):
    """Подсчитать, сколько раз 'item' встречается в списке 'lst', рекурсивно.

    Параметры:
        - lst (list): список для поиска.
        - item: элемент, который нужно найти.

    Результат:
        - int: количество вхождений элемента."""
    if len(lst) == 0:
        return 0
    else:
        if lst[0] == item:
            return 1 + count_occurrences_rec(lst[1:], item)
        else:
            return count_occurrences_rec(lst[1:], item)


my_list = [1, 2, 5, 3, 2, 4, 2, 5]
print(count_occurrences_rec(my_list, 2))
print(count_occurrences_rec(my_list, 5))
print(count_occurrences_rec(my_list, 9))
```
Вывод:

<img width="557" height="292" alt="image" src="https://github.com/user-attachments/assets/c91de224-f668-452f-b18f-fe8007efb9a2" />

## № 2.1.28 Реализуйте рекурсивную функцию digital_root(n), которая находит цифровой корень числа. Цифровой корень — это однозначное число, полученное путем итеративного процесса суммирования цифр. Например, для 65536: 6+5+5+3+6=25, затем 2+5=7. Цифровой корень — 7.
```
def digital_root_rec(n):
    """Найти цифровой корень числа 'n' рекурсивно.

    Параметры:
        - n (int): неотрицательное целое число.

    Результат:
        - int: цифровой корень числа 'n' (от 0 до 9)."""
    if n < 10:
        return n
    else:
        # Суммируем цифры числа
        digit_sum = 0
        for digit in str(n):
            digit_sum += int(digit)
        # Рекурсивно находим цифровой корень суммы
        return digital_root_rec(digit_sum)


print(digital_root_rec(65536))
print(digital_root_rec(942))
print(digital_root_rec(8))
```
Вывод:

<img width="335" height="151" alt="image" src="https://github.com/user-attachments/assets/4769be24-2f61-4c81-b9a6-e96ff4111c1b" />

## № 2.1.29 Напишите рекурсивную функцию для нахождения максимального элемента в списке чисел.
```
def find_max_rec(numbers):
    """Найти максимальный элемент в списке 'numbers' рекурсивно.

    Параметры:
        - numbers (list): непустой список чисел.

    Результат:
        - int, float: максимальное значение в списке."""
    if len(numbers) == 1:
        return numbers[0]
    else:
        # Находим максимум в оставшейся части списка
        max_rest = find_max_rec(numbers[1:])
        # Сравниваем первый элемент с максимумом оставшейся части
        return numbers[0] if numbers[0] > max_rest else max_rest


my_list = [10, 45, 8, 92, 14, 55]
print(find_max_rec(my_list))
```
Вывод:

<img width="620" height="181" alt="image" src="https://github.com/user-attachments/assets/f17b956f-9724-4348-8d74-dec849650558" />

## № 2.1.30 Представьте, что вы рассчитываете сумму вклада с ежегодным начислением процентов. Напишите рекурсивную функцию, которая вычисляет итоговую сумму на счете через определенное количество лет.
```
def calculate_deposit_rec(principal, rate, years):
    """Рассчитать итоговую сумму вклада рекурсивно.

    Параметры:
        - principal (float): начальная сумма вклада.
        - rate (float): годовая процентная ставка (например, 0.05 для 5%).
        - years (int): количество лет.

    Результат:
        - float: итоговая сумма на счете."""
    if years == 0:
        return principal
    else:
        new_principal = principal * (1 + rate)
        return calculate_deposit_rec(new_principal, rate, years - 1)

final_amount = calculate_deposit_rec(1000, 0.08, 5)
print(f"{final_amount:.2f}")
```
Вывод:

<img width="667" height="181" alt="image" src="https://github.com/user-attachments/assets/4b11df85-1d89-4a80-9fca-cc9312a96df0" />

## Вывод
В ходе работы мы научились работать с функциями и подпрограммами в Python,
а также исследовать их преимущества, особенности применения и возможные
недостатки, закрепили навыки создания, вызова и применения различных видов
функций, включая глобальные, локальные, рекурсивные и анонимные.




















