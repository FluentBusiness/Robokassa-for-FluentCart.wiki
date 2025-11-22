# Исследование кейса шлюза Paddle

Изучите реальную реализацию, изучив, как платежный шлюз Paddle был интегрирован в FluentCart Pro. Это исследование случая предоставляет практические сведения и шаблоны, которые вы можете применить к собственной разработке шлюза.

## Обзор

Шлюз Paddle демонстрирует полную готовую к производству реализацию с возможностями:

- Разовые платежи с полным жизненным циклом транзакций
- Платежи по подписке с управлением повторяющимся выставлением счетов
- Комплексная обработка веб-хуков/IPN для обновлений в реальном времени
- Пользовательский опыт оформления заказа с настройкой интерфейса
- Поддержка нескольких сред (тестовые/живые режимы)
- Расширенное управление настройками с динамической конфигурацией
- Интеграция интерфейса с JavaScript SDK
- Обработка ошибок и ведение журнала для надежности в продакшене
- Лучшие практики безопасности с проверкой подписи

Это исследование случая показывает, как реализовать все основные функции платежного шлюза, которые обычно требуются разработчикам сторонних приложений.

## Анализ архитектуры

### Структура файлов

```
fluent-cart-pro/app/Modules/PaymentMethods/PaddleGateway/
├── Paddle.php                    # Основной класс шлюза
├── PaddleSettings.php            # Управление настройками
├── PaddleSubscriptions.php       # Обработка подписок
├── PaddleHelper.php             # Вспомогательные функции
├── Processor.php                # Обработка платежей
├── Confirmations.php            # Подтверждения платежей
├── Price.php                    # Управление ценами
├── Product.php                  # Обработка продуктов
├── SubscriptionsManager.php     # Жизненный цикл подписки
├── API/
│   └── API.php                  # Коммуникация с API
└── Webhook/
    └── IPN.php                  # Обработка веб-хуков
```

### Основная реализация шлюза

#### Класс основного шлюза

```php
class Paddle extends AbstractPaymentGateway
{
    private $methodSlug = 'paddle';
    
    public array $supportedFeatures = [
        'payment',
        'refund', 
        'webhook',
        'subscriptions',
        'custom_payment'
    ];

    public function __construct()
    {
        parent::__construct(
            new PaddleSettings(),
            new PaddleSubscriptions()
        );

        // Регистрация пользовательского фильтра оформления заказа
        add_filter('fluent_cart/payment_methods_with_custom_checkout_buttons', function ($methods) {
            $methods[] = 'paddle';
            return $methods;
        });
    }
}
```

**Ключевые сведения:**

- Использует шаблон композиции с отдельными классами настроек и подписки
- Объявляет все поддерживаемые возможности заранее
- Регистрирует пользовательское поведение оформления заказа во время создания

#### Метаданные шлюза

```php
public function meta(): array
{
    return [
        'title' => __('Paddle', 'fluent-cart-pro'),
        'route' => 'paddle',
        'slug' => 'paddle',
        'description' => __('Pay securely with Paddle - Complete payment solution', 'fluent-cart-pro'),
        'logo' => Vite::getAssetUrl("images/payment-methods/paddle-logo.svg"),
        'icon' => Vite::getAssetUrl("images/payment-methods/paddle-logo.svg"),
        'brand_color' => '#7c3aed',
        'status' => $this->settings->get('is_active') === 'yes',
        'upcoming' => false,
        'supported_features' => $this->supportedFeatures,
        'tag' => 'beta'
    ];
}
```

**Ключевые сведения:**

- Использует систему управления ресурсами (Vite) для значков и логотипов
- Включает визуальное брендирование с цветами бренда
- Показывает статус разработки с тегами
- Статус отражает фактическую конфигурацию настроек

## Архитектура настроек

### Иерархическая структура настроек

```php
class PaddleSettings extends BaseGatewaySettings
{
    public $methodHandler = 'fluent_cart_payment_settings_paddle';

    public static function getDefaults()
    {
        return [
            'is_active' => 'no',
            'provider' => 'api_keys',
            'live_api_key' => '',
            'live_client_token' => '',
            'live_webhook_secret' => '',
            'test_api_key' => '',
            'test_client_token' => '',
            'test_webhook_secret' => '',
            'payment_mode' => 'test',
            'tax_mode' => 'internal',
            // Параметры настройки интерфейса
            'paddle_checkout_theme' => 'light',
            'paddle_checkout_button_text' => 'Pay with Paddle',
            'paddle_checkout_button_color' => '',
            // ... больше настроек
        ];
    }
}
```

**Ключевые сведения:**

- Разделяет живые и тестовые учетные данные
- Включает параметры настройки интерфейса
- Использует описательные ключи настроек
- Предоставляет разумные значения по умолчанию

### Ключи API с учетом среды

```php
public function getApiKey($mode = '')
{
    if (!$mode) {
        $mode = $this->getMode();
    }
    return $this->get($mode . '_api_key');
}

public function getMode()
{
    return $this->get('payment_mode');
}
```

**Ключевые сведения:**

- Динамическое разрешение ключа на основе режима
- Централизованное управление режимом
- Последовательные шаблоны именования

### Важно: Режим оплаты против режима заказа

FluentCart различает два разных "режима":

**Режим оплаты (payment_mode в настройках):** Текущая тестовая/живая конфигурация в настройках платежного шлюза

```php
$this->settings->getMode(); // Возвращает текущий режим оплаты из настроек
```

**Режим заказа ($order->mode):** Режим, зафиксированный при оформлении заказа и сохраненный с заказом

```php
$order->mode; // Возвращает режим, когда был размещен этот конкретный заказ
```

**Рекомендации по использованию:**

- Для вызовов API: Используйте режим заказа из $order->mode для обеспечения согласованности с исходной транзакцией
- Для настроек/конфигурации: Используйте режим оплаты из $this->settings->getMode()
- Для хранения транзакций: Всегда храните payment_mode как $order->mode для сохранения контекста времени оформления заказа
- Для URL транзакций: Используйте сохраненный payment_mode из данных транзакции

## Полная реализация обработки платежей

### Поток разового платежа

```php
class Processor
{
    public function handleSinglePayment(PaymentInstance $paymentInstance)
    {
        $order = $paymentInstance->order;
        $transaction = $paymentInstance->transaction;
        
        // Подготовка данных платежа для внешнего API
        $paymentData = [
            'items' => $this->prepareOrderItems($order),
            'customer' => [
                'email' => $order->email,
                'name' => $order->billing_name,
                'address' => $this->prepareAddress($order)
            ],
            'custom_data' => [
                'fct_transaction_hash' => $transaction->uuid,
                'fct_order_id' => $order->id
            ],
            'checkout' => [
                'url' => $this->getCheckoutUrl($order),
                'success_url' => $this->getSuccessUrl($transaction),
                'cancel_url' => $this->getCancelUrl($order)
            ]
        ];

        // Создание платежа во внешнем шлюзе
        // Всегда явно передавать режим заказа для согласованности
        $response = API::createPaddleObject('transactions', $paymentData, $order->mode);
        
        if (is_wp_error($response)) {
            return [
                'success' => false,
                'message' => $response->get_error_message()
            ];
        }

        // Сохранение внешнего ID платежа для обработки веб-хука
        $transaction->update([
            'vendor_charge_id' => $response['data']['id'],
            'payment_mode' => $order->mode, // Сохранить режим заказа из времени оформления
            'meta' => array_merge($transaction->meta ?? [], [
                'gateway_response' => $response['data']
            ])
        ]);

        return [
            'success' => true,
            'redirect_url' => $response['data']['checkout']['url'],
            'transaction_id' => $response['data']['id']
        ];
    }

    private function prepareOrderItems($order)
    {
        $items = [];
        foreach ($order->items as $item) {
            $items[] = [
                'price_id' => $item->meta['external_price_id'] ?? null,
                'quantity' => $item->quantity,
                'name' => $item->title,
                'description' => $item->description,
                'unit_price' => $item->unit_price * 100, // Преобразовать в центы
                'total_price' => $item->total * 100
            ];
        }
        return $items;
    }
}
```

**Ключевые сведения:**

- Комплексное сопоставление данных заказа с форматом внешнего шлюза
- Включение пользовательских данных для корреляции веб-хуков
- Правильная обработка URL для потока оформления заказа
- Обработка ошибок с интеграцией WP_Error
- Хранение метаданных транзакции для последующей обработки

### Поток платежа по подписке

```php
public function handleSubscriptionPayment(PaymentInstance $paymentInstance)
{
    $order = $paymentInstance->order;
    $subscription = $paymentInstance->subscription;
    $transaction = $paymentInstance->transaction;

    // Подготовка специфичных для подписки данных
    $subscriptionData = [
        'items' => $this->prepareSubscriptionItems($order, $subscription),
        'customer' => $this->prepareCustomerData($order),
        'billing_cycle' => $this->mapBillingCycle($subscription),
        'collection_mode' => 'automatic',
        'proration_billing_mode' => 'prorated_immediately',
        'custom_data' => [
            'fct_subscription_hash' => $subscription->uuid,
            'fct_order_id' => $order->id,
            'fct_transaction_hash' => $transaction->uuid
        ],
        'checkout' => [
            'url' => $this->getCheckoutUrl($order),
            'success_url' => $this->getSuccessUrl($transaction),
            'cancel_url' => $this->getCancelUrl($order)
        ]
    ];

    // Добавить пробный период если применимо
    if ($subscription->trial_days > 0) {
        $subscriptionData['scheduled_change'] = [
            'action' => 'resume',
            'effective_at' => gmdate('Y-m-d\TH:i:s\Z', strtotime('+' . $subscription->trial_days . ' days'))
        ];
    }

    // Создание подписки во внешнем шлюзе
    // Всегда явно передавать режим заказа для согласованности
    $response = API::createPaddleObject('subscriptions', $subscriptionData, $order->mode);

    if (is_wp_error($response)) {
        return [
            'success' => false,
            'message' => $response->get_error_message()
        ];
    }

    // Сохранение данных подписки и транзакции
    $subscription->update([
        'vendor_subscription_id' => $response['data']['id'],
        'status' => 'pending',
        'meta' => array_merge($subscription->meta ?? [], [
            'gateway_response' => $response['data'],
            'billing_cycle_data' => $response['data']['billing_cycle'] ?? []
        ])
    ]);

    $transaction->update([
        'vendor_charge_id' => $response['data']['id'],
        'subscription_id' => $subscription->id,
        'payment_mode' => $order->mode, // Сохранить режим заказа из времени оформления
        'meta' => array_merge($transaction->meta ?? [], [
            'subscription_data' => $response['data']
        ])
    ]);

    return [
        'success' => true,
        'redirect_url' => $response['data']['checkout']['url'],
        'subscription_id' => $response['data']['id']
    ];
}

private function prepareSubscriptionItems($order, $subscription)
{
    $items = [];
    foreach ($order->items as $item) {
        // Сопоставление со структурой ценообразования подписки
        $items[] = [
            'price_id' => $item->meta['recurring_price_id'] ?? $item->meta['external_price_id'],
            'quantity' => $item->quantity,
            'name' => $item->title,
            'description' => $item->description,
            'billing_cycle' => [
                'interval' => $this->mapInterval($subscription->billing_interval),
                'frequency' => $subscription->billing_interval_count ?? 1
            ],
            'unit_price' => $item->unit_price * 100,
            'trial_period' => $subscription->trial_days > 0 ? [
                'interval' => 'day',
                'frequency' => $subscription->trial_days
            ] : null
        ];
    }
    return $items;
}

private function mapBillingCycle($subscription)
{
    $intervalMap = [
        'day' => 'day',
        'week' => 'week', 
        'month' => 'month',
        'year' => 'year'
    ];

    return [
        'interval' => $intervalMap[$subscription->billing_interval] ?? 'month',
        'frequency' => $subscription->billing_interval_count ?? 1
    ];
}
```

**Ключевые сведения:**

- Специфичная для подписки структура данных с циклами выставления счетов
- Обработка пробного периода с запланированными изменениями
- Отдельное хранение подписки и транзакции
- Комплексное сопоставление элементов для повторяющегося ценообразования
- Комплексное хранение метаданных для обработки веб-хуков