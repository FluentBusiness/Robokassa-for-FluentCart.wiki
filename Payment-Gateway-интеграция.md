[Сстраница документации](https://dev.fluentcart.com/payment-methods-integration/)

# Интеграция платежного шлюза

Создание и интеграция пользовательских платежных шлюзов с FluentCart для расширения возможностей обработки платежей за пределами встроенных опций. Это руководство содержит всю информацию, необходимую разработчикам сторонних приложений, для создания надежных платежных интеграций.

## Обзор

Система платежных шлюзов FluentCart разработана с учетом расширяемости, позволяя разработчикам интегрировать любой процессор платежей, при этом обеспечивая последовательный пользовательский опыт и соблюдая лучшие практики WordPress.

### Живой пример

Вы можете протестировать нашу интеграцию PayStack (https://github.com/WPManageNinja/paystack-for-fluent-cart). Доступен с полным исходным кодом и подробной документацией о том, как интегрировать любой пользовательский платежный шлюз.

### Что вы узнаете

- **Архитектура шлюза** - Понимание структуры платежной системы FluentCart
- **Шаги реализации** - Пошаговое руководство по созданию платежного шлюза
- **Методы интеграции** - Как регистрировать и подключаться к FluentCart
- **Пользовательская система событий** - Как использовать пользовательские события FluentCart для интеграции способа оплаты
- **Пример из реальной жизни** - На основе реализации шлюза Paddle
- **Лучшие практики** - Безопасность, обработка ошибок и стандарты WordPress

### Предварительные требования

- PHP 7.4+ и опыт разработки WordPress
- Понимание API платежных шлюзов и веб-хуков
- Базовые знания структуры FluentCart
- Доступ к документации API вашего процессора платежей

### Быстрый старт

Вот минимальный пример, чтобы вы могли начать работу:

```php
<?php
namespace YourPlugin\PaymentMethods\YourGateway;

use FluentCart\App\Modules\PaymentMethods\Core\AbstractPaymentGateway;
use FluentCart\App\Services\Payments\PaymentInstance;

class YourGateway extends AbstractPaymentGateway
{
    public array $supportedFeatures = ['payment', 'refund', 'webhook'];

    public function __construct()
    {
        parent::__construct(new YourGatewaySettings());
    }

    public function meta(): array
    {
        return [
            'title' => __('Your Gateway', 'your-plugin'),
            'route' => 'your_gateway',
            'slug' => 'your_gateway',
            'description' => __('Accept payments with Your Gateway', 'your-plugin'),
            'status' => $this->settings->get('is_active') === 'yes',
        ];
    }

    public function makePaymentFromPaymentInstance(PaymentInstance $paymentInstance)
    {
        // Логика обработки платежа здесь
        return [
            'success' => true,
            'redirect_url' => 'https://your-gateway.com/checkout/...'
        ];
    }
}

// Регистрация шлюза
add_action('fluent_cart/register_payment_methods', function() {
    fluent_cart_api()->registerCustomPaymentMethod('your_gateway', new YourGateway());
});
```

## Основные понятия

### Менеджер шлюзов

FluentCart использует централизованный GatewayManager для обработки всех платежных шлюзов:

```php
// Получить определенный шлюз
$gateway = App::gateway('your_gateway');

// Проверить, существует ли шлюз
if (GatewayManager::has('your_gateway')) {
    // Шлюз зарегистрирован
}

// Получить все шлюзы
$allGateways = GatewayManager::getInstance()->all();
```

### Интеграция интерфейса с пользовательскими событиями

FluentCart использует пользовательскую систему событий для загрузки способов оплаты на странице оформления заказа. Когда клиент выбирает способ оплаты, FluentCart вызывает пользовательское событие в формате:

```
fluent_cart_load_payments_[payment_method_slug]
```

Ваш JavaScript-файл должен прослушивать это событие и обрабатывать процесс оплаты. Вот простой пример:

```javascript
// Пример для простого способа оплаты (например, оплата при доставке)
window.addEventListener("fluent_cart_load_payments_your_gateway", function (e) {
    const submitButton = window.fluentcart_checkout_vars?.submit_button;
    const gatewayContainer = document.querySelector('.fluent-cart-checkout_embed_payment_container_your_gateway');
    
    // Простая реализация
    if (gatewayContainer) {
        gatewayContainer.innerHTML = '<p>Ваши инструкции по оплате здесь.</p>';
    }

    // Включить кнопку оформления заказа
    e.detail.paymentLoader.enableCheckoutButton(submitButton.text);
});
```

Объект события предоставляет следующие важные свойства:

- `e.detail.form` - Элемент формы оформления заказа
- `e.detail.paymentLoader` - Вспомогательный объект для управления состоянием кнопки оформления заказа
- `e.detail.paymentInfoUrl` - URL-адрес для получения информации о платеже
- `e.detail.nonce` - WordPress nonce для безопасных вызовов API

### Процесс оплаты

1. **Регистрация** - Шлюз регистрируется в FluentCart
2. **Конфигурация** - Администратор настраивает параметры шлюза
3. **Обработка платежа** - Клиент инициирует платеж
4. **Обработка веб-хука** - Шлюз обрабатывает подтверждения платежа
5. **Завершение заказа** - FluentCart обновляет статус заказа

## Следующие шаги

- **Полная интеграция** - Пошаговое руководство по интеграции пользовательских способов оплаты с fluent-cart
- **Поля настроек платежного шлюза** - Подробное руководство по созданию полей настроек для вашего пользовательского платежного шлюза

### Примеры

- **Исследование случая шлюза Paddle** - Анализ реальной реализации

Нужна помощь? Ознакомьтесь с документацией по основным способам оплаты FluentCart для получения более подробной технической информации.
