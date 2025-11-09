# Shapes PHP Project

این پروژه یک مثال ساده از **کلاس‌های انتزاعی (abstract classes)** در PHP است که مساحت اشکال هندسی مختلف را محاسبه می‌کند.

## کلاس‌ها

### 1. Shape
- کلاس انتزاعی پایه
- شامل ثابت `UNIT` برای واحد اندازه‌گیری (`cm²`)
- شامل متد انتزاعی `area()` برای محاسبه مساحت

### 2. Rectangle
- ارث‌بری از کلاس `Shape`
- دارای ویژگی‌های `width` و `height`
- متد `area()` مساحت مستطیل را محاسبه می‌کند: `width * height`

### 3. Circle
- ارث‌بری از کلاس `Shape`
- دارای ویژگی `radius`
- متد `area()` مساحت دایره را محاسبه می‌کند: `π * radius²`

## استفاده

```php
$rectangle = new Rectangle(3, 2);
$circle = new Circle(8);

echo "Rectangle area: " . $rectangle->area() . " " . Shape::UNIT . "<br>";
echo "Circle area: " . $circle->area() . " " . Shape::UNIT;
