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