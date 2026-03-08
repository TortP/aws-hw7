# Домашнє завдання: Amazon S3 та Amazon CloudFront

## 1. Створення S3-бакету

Створено S3-бакет з унікальною назвою в AWS Management Console.

![Створений S3-бакет](./1.png)

## 2. Налаштування публічного доступу до S3

Для бакету вимкнено параметр **Block all public access**.

![Налаштування публічного доступу](./2.png)

## 3. Завантаження файлу в S3

Файл успішно завантажено в бакет, що видно у списку об'єктів.

![Список файлів у бакеті](./3.png)

## 4. Створення CloudFront distribution

Створено CloudFront distribution для S3-origin. На скриншоті видно дистрибуцію та її Domain Name.

![CloudFront distribution](./4.png)

## 5. Перевірка політики кешування та доступу

Для distribution налаштовано:

- **Cache policy**: `CachingOptimized`;
- **Allowed HTTP methods**: `GET, HEAD`.

![Політика кешування та HTTP-методи](./5.png)

![ HTTP-методи](./5-1.png)

## 6. Видалення ресурсів

Спочатку CloudFront distribution було переведено у стан **Disable**, після чого видалено.

![Видалення CloudFront distribution](./6.png)

Після очищення S3-бакету бакет було успішно видалено.

![Підтвердження видалення S3-бакету](./6-1.png)