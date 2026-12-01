# ASP.NET Core — Authentication & Authorization

Конспект для технического интервью Senior Fullstack .NET Developer. По каждой из 9 тем — основные понятия, механизмы работы, особенности ASP.NET Core и нюансы, которые важно понимать на Senior-уровне.

## 1. Authentication vs Authorization

**Authentication (аутентификация)** — определение, кто выполняет запрос.

**Authorization (авторизация)** — определение, разрешено ли этому пользователю выполнить конкретную операцию.

В ASP.NET Core:

- `UseAuthentication()` — пытается аутентифицировать пользователя через настроенную схему и установить `HttpContext.User`.

- `UseAuthorization()` — проверяет требования доступа для endpoint.

- `[Authorize]` — требует авторизованного пользователя или выполнения указанной политики.

- `[AllowAnonymous]` — позволяет обращаться к endpoint без требований авторизации.

- `ClaimsPrincipal` — представляет идентичность пользователя и набор его claims.

Типичный порядок:

C#

```csharp
app.UseRouting();

app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
```

При использовании стандартного `WebApplication` часть middleware может добавляться автоматически, но принцип порядка сохраняется.

**401 vs 403:**

- `401 Unauthorized` — аутентификация отсутствует или не прошла успешно.

- `403 Forbidden` — пользователь аутентифицирован, но необходимых прав нет.

**Senior-level нюанс:** аутентификация не означает наличие доступа. Валидный JWT не предоставляет автоматически право читать чужие ресурсы. Проверка принадлежности конкретного ресурса пользователю — отдельная задача авторизации.

## 2. JWT: validation, expiration, claims

JWT — формат токена, который может содержать подписанные claims. На практике чаще используется JWS — подписанный токен из трёх частей:

`Header.Payload.Signature`

- **Header** — алгоритм подписи, тип токена, идентификатор ключа `kid`.

- **Payload** — claims: `sub`, `iss`, `aud`, `exp`, `nbf`, `iat`, роли и другие атрибуты.

- **Signature** — криптографическая подпись, защищающая целостность токена.

JWT по умолчанию **не зашифрован**: payload можно декодировать без секретного ключа.

### Что обязательно валидировать

1. **Signature** — подпись доверенным ключом с разрешённым алгоритмом.

2. **Issuer (`iss`)** — ожидаемый издатель.

3. **Audience (`aud`)** — токен предназначен данному API.

4. **Expiration (`exp`)** — срок действия не истёк.

5. **Not Before (`nbf`)** — токен уже действителен.

6. При необходимости — тип токена, scopes, tenant и дополнительные ограничения.

Конфигурация:

C#

```csharp
builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = "https://identity.example.com";
        options.Audience = "orders-api";

        options.TokenValidationParameters =
            new TokenValidationParameters
            {
                ValidateIssuer = true,
                ValidateAudience = true,
                ValidateLifetime = true,
                ValidateIssuerSigningKey = true,
                ClockSkew = TimeSpan.FromSeconds(30)
            };
    });
```

При `Authority` middleware может получать метаданные OIDC и публичные ключи подписи доверенного identity provider.

### Важные нюансы

- `exp` обычно Unix timestamp в секундах.

- `ClockSkew` допускает небольшую разницу времени между системами; у библиотек может быть ненулевое значение по умолчанию.

- `sub` обозначает субъекта токена, но не обязательно напрямую соответствует `ClaimTypes.NameIdentifier`.

- JWT сам по себе не обеспечивает отзыв токена до истечения срока действия.

- Изменение роли пользователя не изменяет claims в уже выданном JWT.

- Проверка подписи без проверки `aud` и `iss` недостаточна.

- API должен принимать именно предназначенные ему access tokens, а не ID tokens.

**Senior-level вопрос:** как немедленно заблокировать скомпрометированный JWT?

Варианты: короткий TTL, denylist по `jti`, проверка актуальной версии сессии или авторизации, reference tokens с introspection. Каждый вариант добавляет свой компромисс между stateless-обработкой, latency и управляемостью отзыва.

## 3. OAuth 2.0 / OpenID Connect

Главное различие:

- **OAuth 2.0** — протокол делегированной авторизации: как клиент получает разрешение обращаться к защищённому ресурсу.

- **OpenID Connect (OIDC)** — слой аутентификации поверх OAuth 2.0: как клиент получает подтверждение личности пользователя.

### Основные участники OAuth

- Resource Owner — пользователь или другой владелец ресурса.

- Client — приложение, запрашивающее доступ.

- Authorization Server — выдаёт токены.

- Resource Server — API, принимающий access token.

### Основные токены

| Токен | Назначение |
| --- | --- |
| Access Token | Доступ к API |
| Refresh Token | Получение нового access token |
| ID Token | Информация об аутентификации пользователя для OIDC-клиента |

Access token не обязан быть JWT. Он может быть opaque token.

### Основные OAuth flows

**Authorization Code + PKCE** — стандартный выбор для интерактивных приложений, включая SPA, mobile и server-side приложения.

Последовательность:

1. Клиент создаёт `code_verifier` и `code_challenge`.

2. Пользователь перенаправляется на Authorization Server.

3. После входа клиент получает authorization code.

4. Клиент обменивает code и `code_verifier` на токены.

5. Authorization Server проверяет PKCE.

PKCE защищает от использования перехваченного authorization code без соответствующего verifier.

**Client Credentials** — взаимодействие service-to-service без пользовательского контекста.

**Device Authorization Grant** — устройства с ограниченным интерфейсом ввода.

Implicit Flow и Resource Owner Password Credentials считаются устаревшими подходами для современных архитектур.

### Что важно на Senior

- `scope` определяет запрашиваемые права доступа, `audience` — целевой ресурс.

- `state` помогает защитить OAuth redirect flow от подмены и CSRF.

- `nonce` связывает OIDC authentication request с ID token и помогает предотвращать replay.

- PKCE не заменяет проверку `state`, `redirect_uri`, issuer и token validation.

- Identity Provider и API могут принадлежать разным системам.

- OAuth не требует, чтобы access token был доступен JavaScript в браузере: можно использовать BFF (Backend for Frontend).

## 4. Cookie vs Bearer Authentication

Это два разных способа передачи и обработки аутентификационных данных.

| Критерий | Cookie Authentication | Bearer Authentication |
| --- | --- | --- |
| Передача | Заголовок `Cookie` | `Authorization: Bearer ...` |
| Автоматическая отправка браузером | Да, по правилам cookie | Нет, заголовок задаёт клиент |
| Типичный сценарий | Web app, BFF | API, mobile, service-to-service |
| CSRF | Требует внимания | Обычно меньше риск при передаче только через Authorization header |
| XSS | HttpOnly защищает чтение cookie, но не все действия через браузер | Токен в JS-accessible storage доступен при XSS |
| Отзыв | Зависит от схемы cookie и сессий | Зависит от типа токена и инфраструктуры |

**ASP.NET Core Cookie Authentication** обычно хранит защищённый authentication ticket в cookie с помощью Data Protection. Это не обязательно server-side session.

C#

```csharp
builder.Services
    .AddAuthentication("Cookies")
    .AddCookie("Cookies", options =>
    {
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy =
            CookieSecurePolicy.Always;

        options.Cookie.SameSite =
            SameSiteMode.Lax;

        options.SlidingExpiration = true;
    });
```

Ключевые нюансы:

- `HttpOnly` запрещает JavaScript читать cookie.

- `Secure` ограничивает отправку cookie HTTPS-соединениями.

- `SameSite` регулирует отправку в cross-site контексте.

- `SlidingExpiration` продлевает срок действия authentication ticket при соответствующих условиях.

- `Data Protection` keys необходимо согласованно использовать между репликами приложения, иначе возможны ошибки расшифровки cookie.

**Senior-level вопрос:** что предпочтительнее для SPA — JWT в localStorage или HttpOnly cookie?

Часто предпочтительна архитектура BFF с HttpOnly Secure cookie, где access token хранится на серверной стороне. Это уменьшает риск прямой кражи токена через JavaScript, но требует продуманной защиты от CSRF и корректной настройки cookie.

## 5. Refresh Tokens

Refresh Token — долгоживущий credential, позволяющий получать новые access tokens без повторной аутентификации пользователя.

Типичная схема:

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb(13%2C%2013%2C%2013)%22%20viewBox%3D%220%200%20340%20185%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Crect%20x%3D%228%22%20y%3D%228%22%20width%3D%22118%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%2267%22%20y%3D%2229%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EClient%3C%2Ftext%3E%3Crect%20x%3D%22214%22%20y%3D%228%22%20width%3D%22118%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22273%22%20y%3D%2229%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EAuth%20Server%3C%2Ftext%3E%3Crect%20x%3D%22214%22%20y%3D%22137%22%20width%3D%22118%22%20height%3D%2234%22%20rx%3D%226%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.13%22%20stroke%3D%22%2364748b%22%2F%3E%3Ctext%20x%3D%22273%22%20y%3D%22158%22%20font-size%3D%2212%22%20text-anchor%3D%22middle%22%20fill%3D%22currentColor%22%3EAPI%3C%2Ftext%3E%3Cg%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%20stroke-linecap%3D%22round%22%3E%3Cpath%20d%3D%22M126%2025%20H209%20l-6%20-4%20m6%204%20-6%204%22%2F%3E%3Cpath%20d%3D%22M214%2059%20H131%20l6%20-4%20m-6%204%206%204%22%2F%3E%3Cpath%20d%3D%22M126%2091%20H209%20l-6%20-4%20m6%204%20-6%204%22%2F%3E%3Cpath%20d%3D%22M214%20113%20H131%20l6%20-4%20m-6%204%206%204%22%2F%3E%3Cpath%20d%3D%22M126%20154%20H209%20l-6%20-4%20m6%204%20-6%204%22%2F%3E%3C%2Fg%3E%3Cg%20fill%3D%22currentColor%22%20font-size%3D%2210%22%20text-anchor%3D%22middle%22%3E%3Ctext%20x%3D%22170%22%20y%3D%2217%22%3ELogin%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2252%22%3EAccess%20%2B%20Refresh%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%2283%22%3ERefresh%20Token%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22106%22%3ENew%20Tokens%3C%2Ftext%3E%3Ctext%20x%3D%22170%22%20y%3D%22147%22%3EAccess%20Token%3C%2Ftext%3E%3C%2Fg%3E%3C%2Fsvg%3E)

### Основные принципы

- Access token обычно короткоживущий: например, 5–15 минут.

- Refresh token обычно живёт дольше: дни или недели, в зависимости от требований.

- Refresh token должен использоваться только с соответствующим authorization server.

- Refresh tokens необходимо хранить защищённо.

- Для public clients применяют refresh token rotation или sender-constrained tokens.

### Refresh Token Rotation

При каждом обновлении:

1. Клиент отправляет refresh token `R1`.

2. Сервер проверяет его действительность.

3. Выдаёт новый access token и refresh token `R2`.

4. `R1` становится недействительным.

5. Повторное использование `R1` может указывать на компрометацию token family.

Обычно refresh tokens хранят на сервере в виде хешей вместе с метаданными сессии, сроком жизни, статусом и связью между токенами.

**Senior-level нюанс:** два параллельных запроса на обновление могут попытаться использовать один refresh token. Нужны атомарная rotation на сервере и координация refresh-запросов на клиенте.

Также важно различать:

- Logout клиента — удаление локальных credentials.

- Refresh token revocation — запрет дальнейшего обновления токенов.

- Access token revocation — отдельная задача, если access token ещё действителен.

## 6. Policy-based Authorization

ASP.NET Core поддерживает три распространённых подхода:

- Role-based — доступ по ролям.

- Claims-based — доступ по значениям claims.

- Policy-based — доступ на основе набора требований и обработчиков.

Policy-based authorization позволяет вынести бизнес-правила доступа из контроллеров.

### Пример простой политики

C#

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanManageOrders", policy =>
    {
        policy.RequireAuthenticatedUser();
        policy.RequireClaim(
            "permission",
            "orders.manage");
    });
});
```

Применение:

C#

```csharp
[Authorize(Policy = "CanManageOrders")]
[HttpDelete("{id}")]
public IActionResult DeleteOrder(Guid id)
{
    return NoContent();
}
```

### Кастомные требования

Если проверка сложнее, используются:

- `IAuthorizationRequirement` — описание требования.

- `AuthorizationHandler<TRequirement>` — обработчик логики проверки.

- `IAuthorizationService` — программное выполнение проверки.

Например, пользователь может изменять заказ, только если является его владельцем или имеет административное разрешение.

C#

```csharp
public sealed class OrderOwnerRequirement
    : IAuthorizationRequirement;

public sealed class OrderOwnerHandler
    : AuthorizationHandler<
        OrderOwnerRequirement, Order>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OrderOwnerRequirement requirement,
        Order order)
    {
        var userId =
            context.User.FindFirst("sub")?.Value;

        if (userId == order.OwnerId)
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask;
    }
}
```

В реальном приложении имена claims зависят от конфигурации claims mapping.

### Senior-level нюансы

- Несколько requirements внутри policy по умолчанию работают по принципу AND.

- Несколько handlers одного requirement могут реализовать альтернативные способы его выполнения.

- `context.Succeed()` отмечает требование выполненным.

- `context.Fail()` явно фиксирует отказ и влияет на итоговую авторизацию.

- Resource-based authorization позволяет принимать решение с учётом конкретной сущности.

- `[Authorize]` сам по себе не проверяет принадлежность ресурса пользователю.

**Типичный вопрос:** где проверять доступ к конкретному заказу — в контроллере, сервисе или authorization handler?

Часто используется `IAuthorizationService` с resource-based policy. При этом критические бизнес-инварианты должны оставаться защищёнными на уровне application/domain logic, а не зависеть исключительно от HTTP endpoint.

## 7. Roles vs Claims vs Permissions

Эти три понятия часто смешивают.

| Понятие | Что означает | Пример |
| --- | --- | --- |
| Role | Группа или функция пользователя | `Admin`, `Manager` |
| Claim | Утверждение о субъекте | `department=Sales` |
| Permission | Разрешение выполнить действие | `orders.delete` |

### Roles

Удобны при небольшом количестве стабильных категорий пользователей.

C#

```csharp
[Authorize(Roles = "Admin")]
```

Проблемы:

- Role explosion — слишком много комбинаций ролей.

- Сложно выражать доступ на уровне отдельных ресурсов.

- Изменение набора ролей может требовать обновления выданных токенов или сессий.

### Claims

Описывают атрибуты пользователя или контекст аутентификации.

Примеры:

- `sub = 123`

- `tenant_id = company-42`

- `department = finance`

- `scope = orders.read`

Наличие claim ещё не означает, что пользователь имеет право на любую операцию, связанную с этим атрибутом.

### Permissions

Описывают конкретные допустимые действия:

Обычный текст`orders.read
orders.create
orders.update
orders.delete
users.manage`

Один из вариантов архитектуры:

`User → Roles → Permissions → Authorization Policies`

Дополнительно может применяться resource ownership:

`Permission + Resource Owner + Tenant → Access Decision`

### Senior-level нюансы

- RBAC — Role-Based Access Control.

- ABAC — Attribute-Based Access Control.

- ReBAC — Relationship-Based Access Control.

- Роли хорошо подходят для coarse-grained access control.

- Permissions лучше подходят для fine-grained authorization.

- Multi-tenancy требует проверки tenant context и принадлежности ресурса.

- Кеширование permissions ускоряет проверки, но создаёт проблему устаревших прав.

**Важный момент:** нельзя доверять `tenant_id`, `user_id` или роли только потому, что клиент передал их в HTTP-запросе. Они должны быть получены из доверенного контекста и проверены относительно запрашиваемого ресурса.

## 8. CORS, CSRF, Security Headers

### CORS — Cross-Origin Resource Sharing

CORS — механизм браузера, который регулирует доступ JavaScript одного origin к ответам другого origin.

Origin определяется комбинацией:

`scheme + hostname + port`

Например:

`https://app.example.com`

и

`https://api.example.com`

— разные origins.

При необходимости браузер выполняет preflight-запрос `OPTIONS`.

ASP.NET Core:

C#

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Frontend", policy =>
    {
        policy
            .WithOrigins("https://app.example.com")
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowCredentials();
    });
});
```

Важно:

- CORS не является механизмом authentication или authorization.

- CORS не запрещает вызов API через `curl` или серверный HTTP-клиент.

- `AllowAnyOrigin()` нельзя комбинировать с `AllowCredentials()`.

- CORS проверяет origin браузерного запроса, а не право пользователя на ресурс.

- Preflight выполняется не для каждого cross-origin запроса, а при определённых условиях.

### CSRF — Cross-Site Request Forgery

CSRF возникает, когда сторонний сайт заставляет браузер пользователя отправить нежелательный запрос, используя автоматически прикрепляемые credentials.

Основные способы защиты:

- Anti-forgery tokens.

- `SameSite=Lax` или `Strict`, когда применимо.

- Проверка `Origin` и, в некоторых случаях, `Referer`.

- Отказ от GET-запросов, изменяющих состояние.

- Корректная конфигурация cookie и credentialed requests.

В ASP.NET Core предусмотрены antiforgery services и middleware для проверки токенов.

**Различие XSS и CSRF:**

- XSS — выполнение нежелательного JavaScript в контексте доверенного сайта.

- CSRF — выполнение нежелательного запроса от имени пользователя благодаря автоматически отправляемым credentials.

### Security Headers

| Header | Назначение |
| --- | --- |
| `Content-Security-Policy` | Ограничение источников исполняемого и загружаемого контента |
| `Strict-Transport-Security` | Принудительное использование HTTPS |
| `X-Content-Type-Options: nosniff` | Запрет некоторых типов MIME-sniffing |
| `Referrer-Policy` | Управление передачей Referer |
| `X-Frame-Options` | Ограничение встраивания страницы во frame |
| `Permissions-Policy` | Ограничение возможностей браузера |

Для защиты от clickjacking также применяется CSP-директива `frame-ancestors`.

### Senior-level сценарий

SPA на `app.example.com` обращается к API на `api.example.com`, используя cookies.

Нужно учитывать одновременно:

1. CORS и `AllowCredentials`.

2. `credentials: "include"` в Fetch API.

3. Атрибуты `Secure`, `HttpOnly`, `SameSite`.

4. CSRF protection.

5. Совместное использование Data Protection keys, если API работает на нескольких репликах.

При этом cross-origin и cross-site — разные понятия: два поддомена могут быть разными origins, оставаясь same-site.

## 9. Secure Secrets Management

К секретам относятся:

- Database passwords.

- API keys.

- OAuth client secrets.

- JWT signing keys.

- Encryption keys.

- Private certificates.

- Connection strings с credentials.

### Основные принципы

**1. Не хранить production secrets в исходном коде.**

`appsettings.json` подходит для обычной конфигурации, но не должен содержать реальные production credentials в репозитории.

**2. Разделять конфигурацию и секреты.**

Локально можно использовать .NET User Secrets:

Bash

```bash
dotnet user-secrets init

dotnet user-secrets set \
  "ConnectionStrings:MainDb" \
  "Host=localhost;..."
```

User Secrets предназначены для разработки и сами по себе не являются защищённым хранилищем секретов.

**3. Использовать специализированное хранилище.**

Например:

- Azure Key Vault.

- AWS Secrets Manager.

- HashiCorp Vault.

- Kubernetes Secrets в сочетании с соответствующей защитой и управлением доступом.

**4. Использовать managed identities или workload identities.**

Это позволяет обращаться к сервисам без хранения долгоживущих паролей в конфигурации приложения.

**5. Поддерживать secrets rotation.**

Ротация должна учитывать период, когда старые и новые credentials могут одновременно использоваться работающими экземплярами приложения.

### Senior-level нюансы

- Environment variables удобны, но не становятся автоматически безопасным хранилищем.

- Kubernetes Secrets по умолчанию не следует считать полноценным secrets vault.

- Секреты не должны попадать в application logs, exception messages и distributed traces.

- JWT asymmetric private signing keys требуют особой защиты.

- Data Protection keys и JWT signing keys решают разные задачи.

- Потеря Data Protection keys может привести к невозможности расшифровать ранее выданные authentication cookies.

---

## Быстрая самопроверка перед интервью

**8 типичных вопросов Senior-интервью**

0 / 8 открыто

Попробуй ответить самостоятельно, затем раскрой ответ.

---

---

---

---

---

---

---

---

**Главное для Senior:** недостаточно понимать, как выпустить JWT и поставить `[Authorize]`. Нужно уметь спроектировать полный жизненный цикл аутентификации и авторизации: login, token validation, refresh, revocation, fine-grained permissions, защиту браузерного клиента и безопасное управление ключами в распределённой системе.
