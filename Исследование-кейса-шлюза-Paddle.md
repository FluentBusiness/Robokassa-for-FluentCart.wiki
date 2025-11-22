[Страница документации](https://dev.fluentcart.com/payment-methods-integration/paddle-example)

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

# Обработка платежей

## Шаблон делегирования платежей

```php
public function makePaymentFromPaymentInstance(PaymentInstance $paymentInstance)
{
    $order = $paymentInstance->order;

    if ($paymentInstance->subscription) {
        return (new Processor())->handleSubscriptionPayment($paymentInstance);
    }

    return (new Processor())->handleSinglePayment($paymentInstance);
}
```

**Ключевые сведения:**

- Делегирует специализированному классу обработчика
- Четкое разделение между одиночными и платежами по подписке
- Сохраняет принцип единственной ответственности

## Слой коммуникации с API

```php
class API
{
    public static function makeRequest($endpoint, $data = [], $method = 'POST', $mode = '')
    {
        $settings = self::getSettings();
        
        if (!$mode) {
            $mode = $settings->getMode(); // Получить текущий режим оплаты из настроек
        }

        $apiKey = $settings->getApiKey($mode);
        if (empty($apiKey)) {
            return new \WP_Error('paddle_api_key_missing', 'API key is missing');
        }

        $baseUrl = $mode === 'test' 
            ? 'https://sandbox-api.paddle.com' 
            : 'https://api.paddle.com';

        $response = wp_remote_request($baseUrl . $endpoint, [
            'method' => $method,
            'headers' => [
                'Authorization' => 'Bearer ' . $apiKey,
                'Content-Type' => 'application/json',
            ],
            'body' => $method !== 'GET' ? json_encode($data) : null,
            'timeout' => 30
        ]);

        // Обработка ошибок...
        return $decodedBody;
    }
}
```

**Ключевые сведения:**

- Выбор конечной точки с учетом среды
- Последовательная обработка ошибок с WP_Error
- Правильная настройка таймаута
- Аутентификация по токену Bearer
- Возврат к режиму настроек при отсутствии параметра режима
- Лучшая практика: Всегда явно передавать параметр режима для согласованности

## Комплексная реализация веб-хуков/IPN

### Полная архитектура обработки веб-хуков

Шлюз Paddle реализует сложную трехуровневую систему обработки веб-хуков, которая обрабатывает все события оплаты и подписки:

```php
class IPN
{
    private PaddleSettings $settings;

    public function __construct()
    {
        $this->settings = new PaddleSettings();
    }

    /**
     * Инициализировать все обработчики событий веб-хуков
     */
    public function init(): void
    {
        // События жизненного цикла платежа
        add_action('fluent_cart/payments/paddle/webhook_transaction_paid', [$this, 'handleTransactionPaid'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_transaction_completed', [$this, 'handleTransactionCompleted'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_transaction_payment_failed', [$this, 'handleTransactionPaymentFailed'], 10, 1);

        // События жизненного цикла подписки
        add_action('fluent_cart/payments/paddle/webhook_subscription_created', [$this, 'handleSubscriptionActivated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_activated', [$this, 'handleSubscriptionActivated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_updated', [$this, 'handleSubscriptionUpdated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_canceled', [$this, 'handleSubscriptionCanceled'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_paused', [$this, 'handleSubscriptionUpdated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_resumed', [$this, 'handleSubscriptionUpdated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_past_due', [$this, 'handleSubscriptionUpdated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_payment_received', [$this, 'handleSubscriptionPaymentReceived'], 10, 1);

        // События возврата/корректировки
        add_action('fluent_cart/payments/paddle/webhook_adjustment_created', [$this, 'handleAdjustmentCreated'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_adjustment_updated', [$this, 'handleAdjustmentUpdated'], 10, 1);
    }

    /**
     * Основная точка входа и обработки веб-хука
     */
    public function verifyAndProcess()
    {
        $rawPayload = file_get_contents('php://input');
        $payload = json_decode($rawPayload, true);

        if (!$payload) {
            $this->sendResponse(400, 'Invalid JSON payload');
            return;
        }

        // Проверить подпись веб-хука если не отключена
        if (!$this->settings->isWebhookVerificationDisabled()) {
            $webhookSecret = $this->settings->getWebhookSecret();
            if (empty($webhookSecret)) {
                error_log('Paddle Webhook Failed: Webhook secret not configured');
                $this->sendResponse(500, 'Webhook secret not configured');
                return;
            }

            $verifier = new WebhookVerifier($webhookSecret);
            $paddleSignature = $_SERVER['HTTP_PADDLE_SIGNATURE'];

            if (!$verifier->verify($paddleSignature, $rawPayload)) {
                error_log('Paddle Webhook Failed: Invalid webhook signature');
                $this->sendResponse(401, 'Invalid webhook signature');
                return;
            }
        }

        // Получить заказ из данных веб-хука
        $order = PaddleHelper::getOrderFromWebhookData($payload);
        if (!$order) {
            $this->sendResponse(200, 'Order not found');
            return;
        }

        $eventType = Arr::get($payload, 'event_type');

        // Проверить принятые события
        $acceptedEvents = [
            'transaction.paid', 'transaction.completed', 'transaction.payment_failed',
            'adjustment.created', 'adjustment.updated',
            'subscription.created', 'subscription.activated', 'subscription.updated',
            'subscription.canceled', 'subscription.paused', 'subscription.resumed', 
            'subscription.past_due'
        ];

        if (!in_array($eventType, $acceptedEvents)) {
            $this->sendResponse(200, 'Event type not handled');
            return;
        }

        // Записать веб-хук для отладки
        do_action('fluent_cart/paddle_webhook_received', [
            'event_type' => $eventType,
            'data' => $payload,
            'raw' => $rawPayload,
            'order' => $order
        ]);

        // Обработать конкретное событие веб-хука
        $eventTypeFormatted = str_replace('.', '_', $eventType);

        // Обработка обнаружения продления подписки
        if ($eventTypeFormatted === 'transaction_completed' || $eventTypeFormatted === 'transaction_paid') {
            $paddleTransaction = Arr::get($payload, 'data');
            $vendorSubscriptionId = Arr::get($paddleTransaction, 'subscription_id');

            if ($vendorSubscriptionId) {
                $eventTypeFormatted = 'subscription_payment_received';
            }
        }

        // Вызвать конкретный обработчик событий
        if (has_action('fluent_cart/payments/paddle/webhook_' . $eventTypeFormatted)) {
            do_action('fluent_cart/payments/paddle/webhook_' . $eventTypeFormatted, [
                'event_type' => $eventType,
                'data' => $payload,
                'raw' => $rawPayload,
                'order' => $order
            ]);
            
            $this->sendResponse(200, 'Webhook processed successfully');
        } else {
            $this->sendResponse(200, 'No handler found for event type');
        }
    }
}
```

### Индивидуальные обработчики событий

#### Обработчик завершения платежа

```php
public function handleTransactionPaid($webhookData)
{
    $payload = Arr::get($webhookData, 'data');
    $paddleTransaction = Arr::get($payload, 'data');
    $paddleTransactionId = Arr::get($paddleTransaction, 'id');

    // Извлечь пользовательские данные для корреляции
    $customData = Arr::get($paddleTransaction, 'custom_data', []);
    $transactionHash = Arr::get($customData, 'fct_transaction_hash');

    // Найти транзакцию по ID поставщика или хэшу
    $transactionModel = OrderTransaction::query()->where('vendor_charge_id', $paddleTransactionId)->first();

    if (!$transactionModel && $transactionHash) {
        $transactionModel = OrderTransaction::query()->where('uuid', $transactionHash)->first();
    }

    if (!$transactionModel || $transactionModel->status === Status::TRANSACTION_SUCCEEDED) {
        return false;
    }

    // Использовать сервис подтверждения FluentCart
    (new Confirmations())->confirmPaymentSuccessByCharge($transactionModel, [
        'vendor_charge_id' => $paddleTransactionId,
        'charge' => $paddleTransaction
    ]);

    return true;
}
```

#### Обработчик управления подпиской

```php
public function handleSubscriptionActivated($webhookData)
{
    $data = Arr::get($webhookData, 'data');
    $paddleSubscription = Arr::get($data, 'data');
    $order = Arr::get($webhookData, 'order');

    $customData = Arr::get($paddleSubscription, 'custom_data', []);
    $subscriptionHash = Arr::get($customData, 'fct_subscription_hash');
    $vendorSubscriptionId = Arr::get($paddleSubscription, 'id');

    // Найти подписку по ID поставщика или хэшу
    $subscription = Subscription::query()->where('vendor_subscription_id', $vendorSubscriptionId)->first();

    if (!$subscription) {
        $subscription = Subscription::query()->where('uuid', $subscriptionHash)->first();
    }

    if (!$subscription) {
        return false;
    }

    // Обновить подписку с полными данными
    $billCount = OrderTransaction::query()->where('subscription_id', $subscription->id)->count();
    $updateData = [
        'vendor_subscription_id' => Arr::get($paddleSubscription, 'id'),
        'current_payment_method' => 'paddle',
        'status' => PaddleHelper::transformSubscriptionStatus(Arr::get($paddleSubscription, 'status')),
        'bill_count' => $billCount,
        'next_billing_date' => gmdate('Y-m-d H:i:s', strtotime(Arr::get($paddleSubscription, 'next_billed_at'))),
        'vendor_response' => json_encode($paddleSubscription)
    ];

    $oldStatus = $subscription->status;
    $subscription->update($updateData);

    // Вызвать событие активации подписки для новых подписок
    if (in_array($subscription->status, [Status::SUBSCRIPTION_ACTIVE, Status::SUBSCRIPTION_TRIALING]) 
        && !in_array($oldStatus, [Status::SUBSCRIPTION_ACTIVE, Status::SUBSCRIPTION_TRIALING]) 
        && $subscription->bill_count === 0) {
        
        (new SubscriptionActivated($subscription, $order, $order->customer))->dispatch();
    }

    return true;
}
```

#### Обработчик обработки возврата

```php
public function handleAdjustmentCreated($webhookData)
{
    $payload = Arr::get($webhookData, 'data');
    $paddleAdjustment = Arr::get($payload, 'data');
    $paddleAdjustmentId = Arr::get($paddleAdjustment, 'id');
    $action = Arr::get($paddleAdjustment, 'action');

    // Обрабатывать только корректировки возврата
    if ($action !== 'refund') {
        return false;
    }

    $parentTransactionId = Arr::get($paddleAdjustment, 'transaction_id');
    $parentTransaction = OrderTransaction::query()->where('vendor_charge_id', $parentTransactionId)->first();

    if (!$parentTransaction) {
        return false;
    }

    // Рассчитать сумму возврата из элементов корректировки
    $paddleRefundAmount = 0;
    foreach (Arr::get($paddleAdjustment, 'items', []) as $item) {
        $paddleRefundAmount += Arr::get($item, 'totals.total', 0);
    }

    $status = $this->transformAdjustmentStatus(Arr::get($paddleAdjustment, 'status'));

    // Использовать сервис возврата FluentCart
    return \FluentCart\App\Services\Payments\Refund::createOrRecordRefund([
        'vendor_charge_id' => $paddleAdjustmentId,
        'payment_method' => 'paddle',
        'payment_mode' => $parentTransaction->payment_mode, // Использовать сохраненный режим заказа
        'status' => $status,
        'total' => $paddleRefundAmount,
    ], $parentTransaction);
}

public function handleAdjustmentUpdated($webhookData)
{
    $payload = Arr::get($webhookData, 'data');
    $paddleAdjustment = Arr::get($payload, 'data');
    $paddleAdjustmentId = Arr::get($paddleAdjustment, 'id');

    $adjustmentTransaction = OrderTransaction::query()->where('vendor_charge_id', $paddleAdjustmentId)->first();

    if (!$adjustmentTransaction) {
        return false;
    }

    // Обновить статус возврата
    $adjustmentTransaction->update([
        'status' => $this->transformAdjustmentStatus(Arr::get($paddleAdjustment, 'status'))
    ]);

    // Вызвать событие возврата если завершено
    if ($adjustmentTransaction->status === Status::TRANSACTION_REFUNDED) {
        (new OrderRefund($order, $adjustmentTransaction))->dispatch();
    }

    return true;
}
```

#### Обработчик продления подписки

```php
public function handleSubscriptionPaymentReceived($webhookData)
{
    $order = Arr::get($webhookData, 'order');
    $payload = Arr::get($webhookData, 'data');
    $paddleSubscriptionId = Arr::get($payload, 'data.subscription_id');

    // Найти подписку
    $subscriptionModel = Subscription::query()->where('vendor_subscription_id', $paddleSubscriptionId)->first();

    if (!$subscriptionModel) {
        $subscriptionModel = Subscription::query()->where('parent_order_id', $order->id)->first();
    }

    if (!$subscriptionModel) {
        return false;
    }

    // Повторная синхронизация данных подписки из удаленного источника
    $subscriptionModel->reSyncFromRemote();

    return true;
}
```

**Ключевые сведения:**

- Полное покрытие событий: Обрабатывает все события оплаты, подписки и возврата
- Умное обнаружение событий: Автоматически обнаруживает продления подписки против новых платежей
- Интеграция методов сервиса: Использует методы сервиса FluentCart вместо ручного вызова хуков
- Надежная обработка ошибок: Комплексная проверка и ответы на ошибки
- Корреляция данных: Использует поля пользовательских данных для корреляции веб-хуков с локальными записями
- Управление статусом: Правильные преобразования и обновления статуса
- Проверка подписи: Необязательная, но рекомендуемая проверка безопасности
- Интеграция ведения журнала: Использует систему действий FluentCart для отладки

## Реализация веб-хука

### Проверка подписи

```php
public static function verifyWebhook($payload = null, $signature = null, $mode = '')
{
    if ($payload === null) {
        $payload = file_get_contents('php://input');
    }

    if ($signature === null) {
        $signature = $_SERVER['HTTP_PADDLE_SIGNATURE'] ?? '';
    }

    return self::verifyWebhookSignature($payload, $signature, $mode);
}

private static function verifyWebhookSignature($payload, $signature, $mode)
{
    $settings = new PaddleSettings();
    $secret = $settings->getWebhookSecret($mode);
    
    if (!$secret || !$signature) {
        return false;
    }

    // Специфическая логика проверки подписи Paddle
    // Это использует формат и алгоритм подписи Paddle
    return hash_equals($expectedSignature, $signature);
}
```

**Ключевые сведения:**

- Гибкая обработка параметров (позволяет тестирование)
- Выбор секрета с учетом среды
- Использует hash_equals для защиты от атак по времени
- Алгоритмы подписи, специфичные для шлюза

### Обработка событий

```php
class IPN
{
    public function init(): void
    {
        // Регистрация обработчиков событий веб-хука
        add_action('fluent_cart/payments/paddle/webhook_transaction_paid', [$this, 'handleTransactionPaid'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_transaction_completed', [$this, 'handleTransactionCompleted'], 10, 1);
        add_action('fluent_cart/payments/paddle/webhook_subscription_created', [$this, 'handleSubscriptionCreated'], 10, 1);
        // ... больше обработчиков
    }

    public function verifyAndProcess(): void
    {
        $payload = file_get_contents('php://input');
        $signature = $_SERVER['HTTP_PADDLE_SIGNATURE'] ?? '';

        if (!API::verifyWebhook($payload, $signature)) {
            http_response_code(401);
            exit('Unauthorized');
        }

        $data = json_decode($payload, true);
        $this->processWebhookEvent($data);
        
        http_response_code(200);
        exit('OK');
    }
}
```

**Ключевые сведения:**

- Использует систему действий WordPress для обработки событий
- Модульная обработка событий
- Правильные коды HTTP-ответа
- Ранний выход после обработки

# Полная интеграция интерфейса

## Управление несколькими скриптами

```php
public function getEnqueueScriptSrc($hasSubscription = 'no'): array
{
    $paddleJsUrl = 'https://cdn.paddle.com/paddle/v2/paddle.js';

    return [
        [
            'handle' => 'fluent-cart-checkout-sdk-paddle-js',
            'src' => $paddleJsUrl,
        ],
        [
            'handle' => 'fluent-cart-paddle-checkout',
            'src' => Vite::getEnqueuePath('public/payment-methods/paddle-checkout.js'),
            'deps' => ['fluent-cart-checkout-sdk-paddle-js']
        ]
    ];
}

public function getLocalizeData(): array
{
    return [
        'fct_paddle_data' => [
            'translations' => [
                'Paddle SDK is not loaded. Please ensure the Paddle script is included.' => __('Paddle SDK is not loaded...', 'fluent-cart-pro'),
                'Paddle client token is missing or invalid.' => __('Paddle client token is missing or invalid.', 'fluent-cart-pro'),
                'Pay with Paddle' => __('Pay with Paddle', 'fluent-cart-pro'),
                'Secure payment powered by Paddle' => __('Secure payment powered by Paddle', 'fluent-cart-pro'),
                'Order creation failed' => __('Order creation failed', 'fluent-cart-pro'),
                'Failed to create order' => __('Failed to create order', 'fluent-cart-pro'),
                'No Paddle price IDs found in order data. Please ensure Paddle products are properly configured.' => __('No Paddle price IDs found...', 'fluent-cart-pro'),
                'Error: Missing transaction ID' => __('Error: Missing transaction ID', 'fluent-cart-pro'),
                'Payment failed' => __('Payment failed', 'fluent-cart-pro'),
                'An error occurred. Please try again.' => __('An error occurred. Please try again.', 'fluent-cart-pro'),
            ]
        ]
    ];
}
```

## Обработка динамической информации о заказе

```php
public function getOrderInfo(array $data)
{
    $cart = CartHelper::getCart();
    $checkOutHelper = new CartCheckoutHelper(true);
    $shippingChargeData = (new WebCheckoutHandler())->getShippingChargeData($cart);
    $shippingCharge = Arr::get($shippingChargeData, 'charge');
    $totalPrice = $checkOutHelper->getItemsAmountTotal(false) + $shippingCharge;

    $items = $checkOutHelper->getItems();
    $hasSubscription = $this->validateSubscriptions($items);

    $clientToken = $this->settings->getClientToken();
    $settings = $this->settings->get();

    // Подготовить аргументы оплаты интерфейса
    $paymentArgs = [
        'client_token' => $clientToken ?: '',
        'mode' => $this->settings->getMode(), // Текущий режим оплаты из настроек
        'paddle_checkout_button_text' => Arr::get($settings, 'paddle_checkout_button_text', ''),
        'paddle_checkout_button_color' => Arr::get($settings, 'paddle_checkout_button_color', ''),
        'paddle_checkout_button_hover_color' => Arr::get($settings, 'paddle_checkout_button_hover_color', ''),
        'paddle_checkout_button_text_color' => Arr::get($settings, 'paddle_checkout_button_text_color', ''),
        'paddle_checkout_button_font_size' => Arr::get($settings, 'paddle_checkout_button_font_size', '')
    ];

    // Подготовить детали оплаты
    $paymentDetails = [
        'mode' => 'payment',
        'theme' => Arr::get($settings, 'paddle_checkout_theme', 'light'),
        'amount' => Helper::toDecimalWithoutComma($totalPrice),
        'currency' => strtoupper(CurrencySettings::get('currency')),
        'locale' => (new StoreSettings())->get('locale', 'en'),
    ];

    if ($hasSubscription) {
        $paymentDetails['mode'] = 'subscription';
    }

    $this->checkCurrencySupport();

    wp_send_json([
        'status' => 'success',
        'payment_args' => $paymentArgs,
        'intent' => $paymentDetails,
        'has_subscription' => $hasSubscription,
        'message' => __('Order info retrieved!', 'fluent-cart-pro')
    ], 200);
}
```

**Ключевые сведения:**

- Динамическая загрузка ресурсов: Внешний SDK + пользовательские скрипты интеграции
- Реализация JavaScript оформления заказа Paddle
- Реализация JavaScript интерфейса обрабатывает опыт оформления заказа клиента:

```javascript
// Файл: resources/public/payment-methods/paddle-checkout.js
class PaddleCheckout {
    constructor(form, orderHandler, response, paymentLoader) {
        this.form = form;
        this.orderHandler = orderHandler;
        this.data = response;
        this.paymentArgs = response?.payment_args || {};
        this.intent = response?.intent || {};
        this.paymentLoader = paymentLoader;
        this.currentOrderData = null;
        this.$t = this.translate.bind(this);
    }

    translate(string) {
        const translations = window.fct_paddle_data?.translations || {};
        return translations[string] || string;
    }

    init() {
        const paddleButtonContainer = document.querySelector('.fluent-cart-checkout_embed_payment_container_paddle');
        if (!paddleButtonContainer) {
            console.error('Paddle container not found');
            return;
        }

        // Очистить любой существующий контент
        paddleButtonContainer.innerHTML = '';

        // Инициализировать Paddle SDK и создать кнопку
        this.initializePaddleSDK()
            .then(() => {
                this.createPaddleButton(paddleButtonContainer);
            })
            .catch((error) => {
                console.error('Paddle initialization error:', error);
                this.displayErrorMessage(paddleButtonContainer, error.message);
            });
    }

    async initializePaddleSDK() {
        if (typeof Paddle === 'undefined') {
            throw new Error(this.$t('Paddle SDK is not loaded. Please ensure the Paddle script is included.'));
        }

        const clientToken = this.paymentArgs?.client_token;
        const environment = this.paymentArgs?.mode === 'test' ? 'sandbox' : 'production';

        if (!clientToken) {
            throw new Error(this.$t('Paddle client token is missing or invalid.'));
        }

        Paddle.Environment.set(environment);
        Paddle.Initialize({
            token: clientToken.trim(),
            eventCallback: (data) => {
                this.handlePaddleEvent(data);
            }
        });
    }

    createPaddleButton(container) {
        const paddleButton = document.createElement('button');
        paddleButton.id = 'paddle-pay-button';
        paddleButton.className = 'paddle-checkout-button';
        paddleButton.innerHTML = this.$t('Pay with Paddle');
        paddleButton.style.cssText = `
            width: 100%;
            padding: 12px 24px;
            background: #1a73e8;
            color: #fff;
            border: none;
            border-radius: 6px;
            font-weight: 500;
            cursor: pointer;
        `;

        paddleButton.addEventListener('click', async (e) => {
            e.preventDefault();
            await this.handlePaddleButtonClick();
        });

        container.appendChild(paddleButton);
    }

    async handlePaddleButtonClick() {
        try {
            this.paymentLoader?.changeLoaderStatus('processing');
            
            if (typeof this.orderHandler === 'function') {
                const orderData = await this.orderHandler();
                if (!orderData) {
                    throw new Error(this.$t('Failed to create order'));
                }

                // Открыть оверлей оформления заказа Paddle
                await this.openPaddleOverlay(orderData);
            } else {
                throw new Error(this.$t('Order handler is not properly configured'));
            }
        } catch (error) {
            this.paymentLoader?.changeLoaderStatus('Error: ' + error.message);
            this.displayErrorMessage(
                document.querySelector('.fluent-cart-checkout_embed_payment_container_paddle'),
                error.message
            );
        }
    }

    async openPaddleOverlay(orderData) {
        this.currentOrderData = orderData;

        const paddleData = orderData?.response || orderData;
        const items = paddleData?.paddle_price_ids?.map(item => ({
            priceId: item.price_id,
            quantity: parseInt(item.quantity) || 1
        }));

        if (!items || items.length === 0) {
            throw new Error(this.$t('No Paddle price IDs found in order data'));
        }

        Paddle.Checkout.open({
            settings: {
                displayMode: 'overlay',
                theme: this.intent?.theme || 'light',
                locale: this.intent?.locale || 'en'
            },
            items: items,
            customData: {
                fct_order_hash: orderData?.data?.order?.hash || '',
                fct_transaction_hash: orderData?.data?.transaction?.hash || '',
            }
        });
    }

    handlePaddleEvent(eventData) {
        switch (eventData.name) {
            case 'checkout.completed':
                this.handlePaddlePaymentSuccess(eventData.data);
                break;
            case 'checkout.closed':
                this.handlePaddleCheckoutClosed(eventData.data);
                break;
            case 'checkout.payment.failed':
                this.handlePaddlePaymentFailed(eventData.data);
                break;
            case 'checkout.error':
                this.handlePaddleError(eventData.data);
                break;
        }
    }

    async handlePaddlePaymentSuccess(paddleData) {
        try {
            this.paymentLoader?.changeLoaderStatus('confirming');
            const transactionId = paddleData?.transaction_id;

            if (!transactionId) {
                this.paymentLoader?.changeLoaderStatus(this.$t('Error: Missing transaction ID'));
                return;
            }

            const customData = paddleData.custom_data;
            const confirmResponse = await this.confirmPayment(transactionId, customData);

            if (confirmResponse?.redirect_url) {
                this.paymentLoader?.changeLoaderStatus('redirecting');
                window.location.href = confirmResponse.redirect_url;
            }
        } catch (error) {
            this.paymentLoader?.changeLoaderStatus('Error: ' + error.message);
        }
    }

    displayErrorMessage(container, message) {
        const errorDiv = document.createElement('div');
        errorDiv.style.color = 'red';
        errorDiv.textContent = message;
        container.appendChild(errorDiv);
    }
}

// Инициализировать когда FluentCart вызывает событие
window.addEventListener("fluent_cart_load_payments_paddle", function (e) {
    fetch(e.detail.paymentInfoUrl, {
        method: "POST",
        headers: {
            "Content-Type": "application/json",
            "X-WP-Nonce": e.detail.nonce,
        },
        credentials: 'include'
    }).then(async (response) => {
        response = await response.json();
        new PaddleCheckout(e.detail.form, e.detail.orderHandler, response, e.detail.paymentLoader).init();
    }).catch(error => {
        console.error('Failed to load Paddle payment info:', error);
    });
});
```

**Ключевые сведения:**

- Комплексная локализация: Все сообщения, отображаемые пользователю, переведены
- Обработка заказов в реальном времени: Данные корзины обрабатываются по запросу
- Обнаружение подписки: Автоматическое переключение режима на основе содержимого корзины
- Настройка интерфейса: Обширные опции темизации и стилизации
- Проверка валюты: Предварительная проверка поддержки валюты

# Расширенные производственные функции

## Комплексные настройки с динамическими инструкциями

```php
public function fields(): array
{
    $webhookInstructions = $this->getWebhookInstructions();

    $testSchema = [
        'test_api_key' => array(
            'value' => '',
            'label' => __('Sandbox API Key', 'fluent-cart-pro'),
            'type' => 'password',
            'placeholder' => __('Your sandbox API key', 'fluent-cart-pro'),
            'help_text' => __('Get your API key from Paddle Dashboard > Developer Tools > Authentication', 'fluent-cart-pro')
        ),
        'test_client_token' => array(
            'value' => '',
            'label' => __('Sandbox Client Token / Public Key', 'fluent-cart-pro'),
            'type' => 'text',
            'placeholder' => __('Your sandbox client token', 'fluent-cart-pro'),
            'help_text' => __('Optional: Used for frontend checkout integration', 'fluent-cart-pro')
        ),
        'test_webhook_secret' => array(
            'value' => '',
            'label' => __('Sandbox Webhook Secret', 'fluent-cart-pro'),
            'type' => 'password',
            'placeholder' => __('Your sandbox webhook secret', 'fluent-cart-pro'),
            'help_text' => __('Used to verify webhook signatures', 'fluent-cart-pro')
        ),
        'test_webhook_desc' => array(
            'value' => $webhookInstructions,
            'label' => __('Webhook Configuration', 'fluent-cart-pro'),
            'type' => 'html_attr'
        ),
    ];

    // Структура Live аналогична...

    return array(
        'notice' => [
            'value' => $this->renderStoreModeNotice(),
            'label' => __('Store Mode notice', 'fluent-cart-pro'),
            'type' => 'notice'
        ],
        'beta_notice' => [
            'value' => '<p class="text-gray-500">Paddle payment gateway is currently in beta. Please use with caution!</p>',
            'label' => __('Beta Notice', 'fluent-cart-pro'),
            'type' => 'html_attr'
        ],
        'payment_mode' => [
            'type' => 'tabs',
            'schema' => [
                [
                    'type' => 'tab',
                    'label' => __('Live credentials', 'fluent-cart-pro'),
                    'value' => 'live',
                    'schema' => $liveSchema
                ],
                [
                    'type' => 'tab',
                    'label' => __('Test credentials', 'fluent-cart-pro'),
                    'value' => 'test',
                    'schema' => $testSchema
                ]
            ]
        ],
        'paddle_checkout_theme' => [
            'value' => 'light',
            'label' => __('Paddle Checkout Theme', 'fluent-cart-pro'),
            'type' => 'select',
            'options' => [
                'light' => ['label' => __('Light', 'fluent-cart-pro'), 'value' => 'light'],
                'dark' => ['label' => __('Dark', 'fluent-cart-pro'), 'value' => 'dark']
            ],
            'tooltip' => __('Theme to use for Paddle checkout modal', 'fluent-cart-pro')
        ],
        'paddle_checkout_button_text' => [
            'value' => __('Pay with Paddle', 'fluent-cart-pro'),
            'label' => __('Paddle Checkout Button Text', 'fluent-cart-pro'),
            'type' => 'text',
            'placeholder' => __('Pay with Paddle', 'fluent-cart-pro'),
            'tooltip' => __('Text to display on the Paddle checkout button', 'fluent-cart-pro')
        ],
        'paddle_checkout_button_color' => [
            'value' => '',
            'label' => __('Paddle Checkout Button Color', 'fluent-cart-pro'),
            'type' => 'color',
            'tooltip' => __('Color of the Paddle checkout button', 'fluent-cart-pro')
        ],
        'disable_webhook_verification' => [
            'value' => 'no',
            'label' => __('Disable Webhook Verification', 'fluent-cart-pro'),
            'type' => 'checkbox',
            'tooltip' => __('Only disable this for testing purposes. Keep enabled for production.', 'fluent-cart-pro')
        ]
    );
}

public function getWebhookInstructions()
{
    $webhook_url = $this->getWebhookUrl();
    $eventsHtml = $this->getEventshtml();

    // Динамические HTML-инструкции на основе состояния конфигурации
    $instructionsHtml =
        '<div class="paddle-webhook-instructions" style="padding:12px 0;">'
        . '<p><strong>' . esc_html__('Webhook URL:', 'fluent-cart-pro') . '</strong> '
        . '<code class="copyable-content" data-copy="' . esc_attr($webhook_url) . '">' . esc_html($webhook_url) . '</code></p>'
        . '<p>' . esc_html__('You should configure your Paddle webhooks to get all updates of your payments remotely.', 'fluent-cart-pro') . '</p>'
        . '<p>' . esc_html__('Select the following events:', 'fluent-cart-pro') . '</p>'
        . '<p style="display:flex; align-items:center; flex-wrap:wrap; gap:8px 4px;">' . wp_kses_post($eventsHtml) . '</p>'
        . '</div>';

    return $instructionsHtml;
}
```

## Поддержка нескольких сред с безопасностью

```php
public static function beforeSettingsUpdate($data, $oldSettings): array
{
    $mode = Arr::get($data, 'payment_mode', 'live');
    $apiKeyField = $mode . '_api_key';
    
    // Шифровать конфиденциальные данные перед хранением
    $data[$apiKeyField] = Helper::encryptKey($data[$apiKeyField]);
    
    return $data;
}

public static function validateSettings($data): array
{
    $mode = Arr::get($data, 'payment_mode', 'live');
    $apiKey = Arr::get($data, $mode . '_api_key');

    if (empty($apiKey)) {
        return [
            'status' => 'failed',
            'message' => __('API key is required.', 'fluent-cart-pro')
        ];
    }

    // Можно добавить проверку подключения к API здесь
    // $testResponse = API::testConnection($apiKey, $mode);
    
    return [
        'status' => 'success',
        'message' => __('Paddle gateway credentials verified successfully!', 'fluent-cart-pro')
    ];
}
```

## Управление валютами и URL транзакций

```php
public function isCurrencySupported(): bool
{
    $supportedCurrencies = [
        'USD', 'EUR', 'GBP', 'JPY', 'AUD', 'CAD', 'CHF', 'HKD', 'SGD', 'SEK',
        'ARS', 'BRL', 'CNY', 'COP', 'CZK', 'DKK', 'HUF', 'ILS', 'INR', 'KRW',
        'MXN', 'NOK', 'NZD', 'PLN', 'RUB', 'THB', 'TRY', 'TWD', 'UAH', 'VND', 'ZAR'
    ];

    return in_array(strtoupper(CurrencySettings::get('currency')), $supportedCurrencies);
}

public function getTransactionUrl($url, $data)
{
    if (Arr::get($data, 'transaction_type') === 'refund') {
        $parentTransaction = OrderTransaction::query()->where('id', Arr::get($data, 'transaction.meta.parent_id'))->first();
        $data['vendor_charge_id'] = $parentTransaction->vendor_charge_id;
    }

    // Использовать payment_mode из данных транзакции (сохраненный режим заказа во время оформления)
    if (Arr::get($data, 'payment_mode') === 'test') {
        return 'https://sandbox-vendors.paddle.com/transactions-v2/' . Arr::get($data, 'vendor_charge_id');
    }

    return 'https://vendors.paddle.com/transactions-v2/' . Arr::get($data, 'vendor_charge_id');
}

public function getSubscriptionUrl($url, $data)
{
    // Использовать payment_mode из данных подписки (сохраненный режим заказа во время оформления)
    if (Arr::get($data, 'payment_mode') === 'test') {
        return 'https://sandbox-vendors.paddle.com/subscriptions-v2/' . Arr::get($data, 'vendor_subscription_id');
    }

    return 'https://vendors.paddle.com/subscriptions-v2/' . Arr::get($data, 'vendor_subscription_id');
}
```

## Обработка URL успеха и отмены

```php
public function getSuccessUrl($transaction, $args = [])
{
    $paymentHelper = new PaymentHelper($this->getMeta('route'));
    return $paymentHelper->successUrl($transaction->uuid, $args);
}

public static function getCancelUrl(): string
{
    $checkoutPage = (new StoreSettings())->getCheckoutPage();
    $cartHash = $_GET['fct_cart_hash'] ?? '';
    
    if ($cartHash) {
        return add_query_arg([
            'fct_cart_hash' => $cartHash
        ], $checkoutPage);
    }
    
    return $checkoutPage;
}
```

**Ключевые сведения:**

- Динамическая конфигурация: Интерфейс настроек изменяется на основе состояния конфигурации
- Подход с приоритетом безопасности: Шифрование ключа API и безопасное хранение
- Осведомленность о среде: Все URL и конечные точки специфичны для среды
- Комплексная проверка: Проверка настроек с опциональным тестированием API
- Пользовательский опыт: Полезные инструкции и копируемый контент
- Готовность к продакшену: Обширные опции настройки для брендинга
- Управление URL: Правильная обработка URL успеха/отмены с сохранением состояния корзины

## Шаблон регистрации

```php
public static function register()
{
    fluent_cart_api()->registerCustomPaymentMethod('paddle', new self());
}
```

**Ключевые сведения:**

- Простой статический метод регистрации
- Шаблон самосоздания
- Вызывается из файла загрузки

## Комплексные извлеченные уроки

### 1. Полное управление жизненным циклом платежей
- Разовые платежи: Полный поток транзакций от создания до подтверждения
- Платежи по подписке: Сложные циклы выставления счетов, пробные периоды и обработка продления
- Обработка возвратов: Комплексное управление корректировками и возвратами
- Синхронизация статуса: Обновления статуса в реальном времени через веб-хуки

### 2. Трехуровневая архитектура веб-хуков
- Точка входа: Один метод handleIPN() для всего трафика веб-хуков
- Центральный процессор: verifyAndProcess() с проверкой подписи и маршрутизацией
- Обработчики событий: Конкретные обработчики для каждого типа события с использованием сервисов FluentCart
- Обработка ошибок: Комплексные коды HTTP-ответа и ведение журнала

### 3. Интеграция методов сервиса
- StatusHelper: Автоматическая синхронизация статуса заказа и вызов хуков
- Сервис возврата: Полное управление транзакциями возврата
- SubscriptionService: Обработка жизненного цикла подписки и продления
- Сервис подтверждения: Подтверждение платежа со сложной обработкой данных

### 4. Безопасность, готовая к продакшену
- Проверка подписи: Необязательная, но рекомендуемая проверка подписи веб-хука
- Шифрование ключа API: Безопасное хранение конфиденциальных учетных данных
- Разделение сред: Полная изоляция тестового/живого режима
- Проверка ввода: Комплексная проверка и очистка данных

### 5. Архитектура расширенных настроек
- Динамическая конфигурация: Интерфейс, который изменяется на основе текущих настроек
- Интерфейс с вкладками: Чистое разделение тестовых/живых учетных данных
- Визуальная настройка: Обширные опции темизации и брендинга
- Полезные инструкции: Динамическое руководство по настройке веб-хука

### 6. Совершенство интеграции интерфейса
- Загрузка нескольких скриптов: Внешний SDK + пользовательские скрипты интеграции
- Комплексная локализация: Все сообщения, отображаемые пользователю, переведены
- Обработка в реальном времени: Динамическая обработка заказа и корзины
- Настройка интерфейса: Обширные опции внешнего вида оформления заказа

### 7. Сложность управления подписками
- Сопоставление цикла выставления счетов: Сложная обработка интервала и частоты
- Поддержка пробного периода: Запланированная активация после пробных периодов
- Обнаружение продления: Умное обнаружение подписки против разовых платежей
- Преобразование статуса: Специфичное для шлюза сопоставление со статусом FluentCart

### 8. Шаблоны архитектуры данных
- Пользовательские поля данных: Корреляция веб-хуков через пользовательские метаданные
- Комплексное хранение: Полное хранение ответов шлюза для отладки
- Сопоставление статуса: Двунаправленное преобразование статуса
- Отношения транзакций: Родительско-дочерние отношения для возвратов

## Применение к разработке вашего шлюза

### Существенные шаблоны реализации

#### Структура класса шлюза

```php
// Полное объявление функций
public array $supportedFeatures = ['payment', 'refund', 'webhook', 'subscriptions'];

// Композиция вместо наследования
public function __construct() {
    parent::__construct(new YourSettings(), new YourSubscriptions());
}
```

#### Делегирование обработки платежей

```php
// Чистое разделение обязанностей
public function makePaymentFromPaymentInstance(PaymentInstance $instance) {
    if ($instance->subscription) {
        return (new Processor())->handleSubscriptionPayment($instance);
    }
    return (new Processor())->handleSinglePayment($instance);
}
```

#### Реализация архитектуры веб-хуков

```php
// Шаблон трех слоев
public function handleIPN() { $this->verifyAndProcess(); }
private function verifyAndProcess() { /* проверка + маршрутизация */ }
public function handleSpecificEvent($data) { /* использовать методы сервиса */ }
```

#### Использование методов сервиса

```php
// Использовать сервисы FluentCart вместо ручных хуков
(new StatusHelper($order))->syncOrderStatuses($transaction);
Refund::createOrRecordRefund([...], $parentTransaction);
SubscriptionService::recordManualRenewal($subscription, $transaction, $args);
```

#### Реализация конфигурации с учетом среды

```php
// Динамическая конфигурация на основе режима
public function getApiKey($mode = '') {
    if (!$mode) $mode = $this->getMode(); // Получает режим оплаты из настроек
    return $this->get($mode . '_api_key');
}

// Вызовы API должны использовать режим заказа для согласованности
API::createTransaction($data, $order->mode); // Использовать режим заказа
```

#### Лучшие практики управления режимом

```php
// ✅ Правильно: Сохранить режим заказа с транзакцией
$transaction->update(['payment_mode' => $order->mode]);

// ✅ Правильно: Всегда явно передавать режим в вызовы API
API::createTransaction($data, $order->mode);
API::refundTransaction($transactionId, $order->mode);

// ✅ Правильно: Использовать режим оплаты для настроек
$apiKey = $this->settings->getApiKey($this->settings->getMode());

// ⚠️ Работает, но не рекомендуется: Полагаться на откат
API::createTransaction($data); // Откатывается к режиму настроек

// ❌ Неправильно: Не смешивать режимы
$transaction->update(['payment_mode' => $this->settings->getMode()]);
```

### Критические факторы успеха

- Использовать слой сервиса FluentCart: Никогда не вызывать хуки вручную - использовать методы сервиса
- Реализовать полную обработку веб-хуков: Покрыть все события жизненного цикла платежей
- Понимать управление режимом: Использовать $order->mode для вызовов API, $this->settings->getMode() для конфигурации
- Всегда передавать режим явно: Не полагаться на откаты - явно передавать режим во все вызовы API
- Планировать для подписок: Даже если не в начальной области, проектировать архитектуру для поддержки их
- Безопасность в первую очередь: Реализовать проверку подписи и безопасное хранение учетных данных
- Осведомленность о среде: Поддержка тестовых/живых режимов во всей реализации
- Комплексная обработка ошибок: Правильные HTTP-ответы, ведение журнала и обратная связь с пользователем
- Интеграция интерфейса: Планировать интеграцию JavaScript SDK и настройку интерфейса
- Соображения продакшена: Поддержка валют, управление URL, связывание транзакций

### Рамка решений архитектуры

- Композиция вместо наследования: Отдельные классы настроек, подписок и обработки
- Интеграция слоя сервиса: Использовать встроенные сервисы FluentCart для всех основных операций
- Веб-хуки, управляемые событиями: Использовать действия WordPress для гибкой обработки событий веб-хуков
- Разделение среды: Полная изоляция между тестовыми и живыми конфигурациями
- Безопасность по умолчанию: Реализовать все меры безопасности с самого начала
- Расширяемый дизайн: Планировать будущие функции, такие как подписки и расширенные опции

Это комплексное исследование случая демонстрирует, что полная реализация платежного шлюза требует тщательного внимания к жизненным циклам платежей, архитектуре веб-хуков, интеграции сервисов, безопасности и пользовательскому опыту - все работает вместе в связной, готовой к продакшену системе.

## Применение к вашему шлюзу

### Шаблоны кода для принятия

#### Структура настроек

```php
// Получатели с учетом среды
public function getApiKey($mode = '') {
    if (!$mode) $mode = $this->getMode();
    return $this->get($mode . '_api_key');
}
```

#### Обработка ошибок

```php
// Последовательные ответы об ошибках
if (is_wp_error($response)) {
    return new \WP_Error('gateway_error', $response->get_error_message());
}
```

#### Проверка веб-хуков

```php
// Всегда проверять веб-хуки
if (!$this->verifyWebhookSignature($payload, $signature)) {
    http_response_code(401);
    exit('Unauthorized');
}
```

#### Обнаружение функций

```php
// Четко объявить поддерживаемые функции
public array $supportedFeatures = ['payment', 'refund', 'subscriptions', 'webhook'];
```

### Решения архитектуры

- Использовать композицию вместо наследования для сложной функциональности
- Разделить коммуникацию с API в выделенные классы
- Реализовать надлежащую проверку на уровне настроек
- Планировать локализацию с самого начала
- Проектировать для тестируемости с внедрением зависимостей

**Далее:** Начните интегрировать пользовательские платежные шлюзы с FluentCart.