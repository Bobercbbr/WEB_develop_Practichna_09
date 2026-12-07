# Практична робота № 9. Автентифікація та авторизація в NestJS

**Виконав:** Бартко Богдан Романович  
**Курс:** 4  
**Група:** КН 43  
**Дисципліна:** WEB-розробка  
**Рік:** 2026

## Мета роботи

- Опанувати реєстрацію та вхід користувачів у NestJS.
- Зберігати паролі лише у вигляді bcrypt-хешу, без відкритого пароля в базі.
- Видавати JWT access-токен після успішного входу та перевіряти його Passport-стратегією.
- Захистити маршрути глобальним guard-ом і відкривати окремі маршрути декоратором `@Public()`.
- Реалізувати рольову авторизацію (RBAC) через `@Roles()` і `RolesGuard`.
- Отримувати поточного користувача в контролері параметричним декоратором `@CurrentUser()`.

## Варіант

Варіант 1 - електроніка та гаджети. Каталог із попередньої роботи розширено користувачами та рольовою моделлю доступу.

| Роль | Призначення | Дозволені операції |
|---|---|---|
| `ADMIN` | адміністратор магазину | усі операції з каталогом, зокрема видалення |
| `STORE_MANAGER` | керівник магазину | створення, редагування, відновлення і видалення товарів, брендів і характеристик |
| `CUSTOMER` | покупець | перегляд каталогу без змін |

Публічними є перегляд гаджетів, брендів і характеристик. Усі зміни каталогу доступні лише `STORE_MANAGER` та `ADMIN`.

Реалізовано перший і другий рівні завдання, що відповідає критерію «Добре». Третій рівень із refresh-токенами в `httpOnly`-cookie у цій роботі не виконувався.

## Середовище

| Компонент | Версія |
|---|---|
| ОС | Windows 10 Pro 22H2 (19045) |
| Node.js | 22.23.4 |
| npm | 12.2.3 |
| NestJS | 12.0.1 |
| `@nestjs/jwt` | 12.0.5 |
| `@nestjs/passport` | 12.0.2 |
| `passport` / `passport-jwt` | 0.7.0 / 4.0.1 |
| `bcrypt` | 6.0.0 |
| TypeORM | 1.1.4 |
| `@nestjs/typeorm` | 12.0.3 |
| Драйвер `pg` | 8.23.1 |
| PostgreSQL | 16.16 (`postgres:16-alpine` у Docker) |
| Docker Engine | 29.10.1 |
| Visual Studio Code | 1.149.0 |
| REST Client | 0.25.1 |

Контейнер PostgreSQL `nest_store_db_lab9` опубліковано на порту `5435`, застосунок працює на `3002`. Порти `5432` і `3000` зайняті попередніми лабораторними роботами, тому використано вільні.

## Структура проєкту

```text
lab9-nest/
├── docker-compose.yml
├── requests.http
├── screenshots/
├── src/
│   ├── auth/
│   │   ├── decorators/
│   │   │   ├── current-user.decorator.ts
│   │   │   ├── public.decorator.ts
│   │   │   └── roles.decorator.ts
│   │   ├── dto/
│   │   │   ├── login.dto.ts
│   │   │   └── register.dto.ts
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts
│   │   │   └── roles.guard.ts
│   │   ├── interfaces/
│   │   │   ├── authenticated-user.interface.ts
│   │   │   ├── jwt-payload.interface.ts
│   │   │   └── public-user.interface.ts
│   │   ├── strategies/jwt.strategy.ts
│   │   ├── auth.controller.ts
│   │   ├── auth.module.ts
│   │   └── auth.service.ts
│   ├── users/
│   │   ├── entities/user.entity.ts
│   │   ├── enums/role.enum.ts
│   │   ├── users.module.ts
│   │   └── users.service.ts
│   ├── brands/
│   ├── features/
│   ├── gadgets/
│   ├── database/
│   │   ├── data-source.ts
│   │   └── migrations/
│   │       ├── 1796570197937-InitialRelations.ts
│   │       ├── 1796570350744-AddFeaturesManyToMany.ts
│   │       └── 1796573188758-AddUsers.ts
│   ├── app.module.ts
│   └── main.ts
├── test/
│   ├── auth.e2e-spec.ts
│   └── gadgets.e2e-spec.ts
├── .env.example
└── package.json
```

## Схема даних

```mermaid
erDiagram
    BRANDS ||--o{ GADGETS : "1:M"
    GADGETS }o--o{ FEATURES : "M:N"

    USERS {
        uuid id PK
        varchar email UK
        varchar passwordHash
        enum role
        timestamptz createdAt
        timestamptz updatedAt
    }
    BRANDS {
        uuid id PK
        varchar name UK
        varchar country
    }
    GADGETS {
        uuid id PK
        varchar title
        numeric price
        integer warrantyMonths
        varchar cpu
        integer ramGb
        uuid brand_id FK
    }
    FEATURES {
        uuid id PK
        varchar name UK
    }
    GADGET_FEATURES {
        uuid gadget_id FK
        uuid feature_id FK
    }
```

Таблиця `users` не пов'язана зовнішніми ключами з каталогом: у цій роботі вона відповідає лише за автентифікацію та роль користувача. Поле `role` має тип `users_role_enum` зі значеннями `ADMIN`, `STORE_MANAGER`, `CUSTOMER` і типове значення `CUSTOMER`.

## Хід виконання

### Рівень 1. Реєстрація, вхід і JWT-автентифікація

#### 1.1. Сутність користувача

Створено `UserEntity` з унікальним email, хешем пароля, роллю та часовими мітками. Відкритий пароль у сутності відсутній:

```ts
@Entity('users')
export class UserEntity {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column({ type: 'varchar', length: 255, unique: true })
  email: string;

  // Зберігається лише bcrypt-хеш, відкритий пароль не потрапляє в базу.
  @Column({ type: 'varchar', length: 255 })
  passwordHash: string;

  @Column({ type: 'enum', enum: Role, default: Role.CUSTOMER })
  role: Role;

  @CreateDateColumn({ type: 'timestamp with time zone' })
  createdAt: Date;

  @UpdateDateColumn({ type: 'timestamp with time zone' })
  updatedAt: Date;
}
```

![Сутність користувача](screenshots/01-user-entity.png)

*Рисунок 1 - `src/users/entities/user.entity.ts`: унікальний email, `passwordHash` замість пароля, enum-роль і часові мітки.*

#### 1.2. Реєстрація та хешування пароля

`AuthService.register` перевіряє дублікат email, хешує пароль bcrypt-ом із 10 раундами та повертає користувача без хешу:

```ts
const SALT_ROUNDS = 10;

async register(dto: RegisterDto): Promise<PublicUser> {
  const existing = await this.usersService.findByEmail(dto.email);

  if (existing) {
    throw new ConflictException('Користувач з таким email вже існує');
  }

  const passwordHash = await bcrypt.hash(dto.password, SALT_ROUNDS);
  const user = await this.usersService.create({
    email: dto.email,
    passwordHash,
    role: Role.CUSTOMER,
  });

  return this.toPublicUser(user);
}
```

DTO перевіряють формат email і довжину пароля. Пароль коротший за 6 символів відхиляється з кодом 400:

```ts
export class RegisterDto {
  @IsEmail({}, { message: 'email має бути коректною адресою' })
  @MaxLength(255, { message: 'email не може бути довшим за 255 символів' })
  email: string;

  @IsString({ message: 'password має бути рядком' })
  @MinLength(6, { message: 'password має містити щонайменше 6 символів' })
  @MaxLength(72, { message: 'password не може бути довшим за 72 символи' })
  password: string;
}
```

![Сервіс автентифікації](screenshots/02-auth-service.png)

*Рисунок 2 - `src/auth/auth.service.ts`: перевірка дубліката, `bcrypt.hash` із 10 раундами, перевірка пароля та підпис JWT.*

#### 1.3. Вхід і видача токена

Під час входу пароль порівнюється з хешем, а в токен записуються `sub`, `email` і `role`. Для невідомого email і неправильного пароля повертається однакова відповідь, щоб не розкривати наявність акаунта:

```ts
async login(dto: LoginDto): Promise<LoginResult> {
  const user = await this.usersService.findByEmail(dto.email);
  const isPasswordValid = user
    ? await bcrypt.compare(dto.password, user.passwordHash)
    : false;

  if (!user || !isPasswordValid) {
    throw new UnauthorizedException('Невірні облікові дані');
  }

  const payload: JwtPayload = {
    sub: user.id,
    email: user.email,
    role: user.role,
  };

  return { accessToken: await this.jwtService.signAsync(payload) };
}
```

`JwtModule` підписує токен секретом із `JWT_ACCESS_SECRET`, термін дії становить 15 хвилин:

```ts
JwtModule.register({
  secret: process.env.JWT_ACCESS_SECRET ?? 'accessSecretKey',
  signOptions: { expiresIn: '15m' },
})
```

#### 1.4. JWT-стратегія

`JwtStrategy` витягує токен із заголовка `Authorization: Bearer`, перевіряє підпис і термін дії, а результат `validate` автоматично записує в `req.user`:

```ts
@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor() {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: process.env.JWT_ACCESS_SECRET ?? 'accessSecretKey',
    });
  }

  // Результат автоматично записується в req.user.
  validate(payload: JwtPayload): AuthenticatedUser {
    return {
      id: payload.sub,
      email: payload.email,
      role: payload.role,
    };
  }
}
```

![JWT-стратегія](screenshots/03-jwt-strategy.png)

*Рисунок 3 - `src/auth/strategies/jwt.strategy.ts`: токен береться з Bearer-заголовка, термін дії перевіряється, `validate` формує `req.user`.*

#### 1.5. Профіль користувача

Маршрут `GET /auth/me` повертає профіль поточного користувача без `passwordHash`. Ідентифікатор береться з токена через `@CurrentUser('id')`:

```ts
@Get('me')
getMe(@CurrentUser('id') userId: string) {
  return this.authService.getProfile(userId);
}
```

```ts
private toPublicUser(user: UserEntity): PublicUser {
  return {
    id: user.id,
    email: user.email,
    role: user.role,
    createdAt: user.createdAt,
    updatedAt: user.updatedAt,
  };
}
```

#### 1.6. Перевірка сценаріїв автентифікації

Усі запити виконано через `curl` до запущеного застосунку. У відповідях видно коди 201, 409, 400, 401 і 200, а також профіль без поля `passwordHash`:

![Перевірка реєстрації та входу](screenshots/08-auth-flow.png)

*Рисунок 4 - реєстрація 201, повторний email 409, короткий пароль 400, неправильний пароль 401, вхід 200 з `accessToken`, `GET /auth/me` 200 без `passwordHash`.*

### Рівень 2. Глобальний захист і рольова авторизація

#### 2.1. Декоратор `@Public()`

Декоратор записує метадані `isPublic`, які читає guard. Завдяки цьому реєстрація, вхід і перегляд каталогу працюють без токена:

```ts
export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

#### 2.2. Глобальний `JwtAuthGuard`

Guard зареєстрований через `APP_GUARD`, тому захищає всі маршрути застосунку. Перед перевіркою токена він читає метадані `@Public()` і пропускає відкриті маршрути:

```ts
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private readonly reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext) {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      return true;
    }

    return super.canActivate(context);
  }
}
```

Порядок guard-ів важливий: спочатку `JwtAuthGuard` заповнює `req.user`, потім `RolesGuard` читає роль. Обидва підключені в кореневому модулі:

```ts
providers: [
  // Порядок важливий: спершу JWT ставить req.user, потім RolesGuard читає роль.
  { provide: APP_GUARD, useClass: JwtAuthGuard },
  { provide: APP_GUARD, useClass: RolesGuard },
],
```

![Глобальні guard-и](screenshots/06-app-module-guards.png)

*Рисунок 5 - `src/app.module.ts`: підключення `UsersModule` і `AuthModule`, конфігурація TypeORM та порядок глобальних guard-ів.*

#### 2.3. Декоратор `@Roles()` і `RolesGuard`

`@Roles()` записує список дозволених ролей, а `RolesGuard` порівнює з ними роль із токена. Якщо ролі немає або вона не підходить, повертається 403 з однаковим текстом:

```ts
canActivate(context: ExecutionContext): boolean {
  const requiredRoles = this.reflector.getAllAndOverride<Role[]>(ROLES_KEY, [
    context.getHandler(),
    context.getClass(),
  ]);

  if (!requiredRoles?.length) {
    return true;
  }

  const user = context.switchToHttp().getRequest<{ user?: AuthenticatedUser }>().user;

  if (!user || !requiredRoles.includes(user.role)) {
    throw new ForbiddenException('Недостатньо прав для виконання операції');
  }

  return true;
}
```

![RolesGuard](screenshots/04-roles-guard.png)

*Рисунок 6 - `src/auth/guards/roles.guard.ts`: читання метаданих `@Roles()`, перевірка ролі та `ForbiddenException` з українським повідомленням.*

#### 2.4. Декоратор `@CurrentUser()`

Декоратор повертає або весь об'єкт користувача, або окреме поле. Це прибирає потребу щоразу писати `req.user`:

```ts
// @CurrentUser() повертає весь об'єкт, @CurrentUser('id') - окреме поле.
export const CurrentUser = createParamDecorator(
  (data: keyof AuthenticatedUser | undefined, ctx: ExecutionContext) => {
    const user = ctx.switchToHttp().getRequest<{ user?: AuthenticatedUser }>().user;

    return data ? user?.[data] : user;
  },
);
```

#### 2.5. Захист контролерів каталогу

Перегляд каталогу позначено `@Public()`, а зміни - `@Roles(Role.STORE_MANAGER, Role.ADMIN)`. Однакова схема застосована до гаджетів, брендів і характеристик:

```ts
@Post()
@Roles(Role.STORE_MANAGER, Role.ADMIN)
create(@Body() dto: CreateGadgetDto) {
  return this.gadgetsService.create(dto);
}

@Get()
@Public()
findAll(@Query() query: PaginationQueryDto) {
  return this.gadgetsService.findAll(query);
}

@Get(':id')
@Public()
findOne(@Param('id', ParseUUIDPipe) id: string) {
  return this.gadgetsService.findOne(id);
}
```

![Контролер із RBAC](screenshots/05-controller-rbac.png)

*Рисунок 7 - `src/gadgets/gadgets.controller.ts`: публічні `GET`, захищені `POST`, `PATCH`, `PATCH /:id/restore` і `DELETE`.*

#### 2.6. Перевірка рольового доступу

Покупець із роллю `CUSTOMER` бачить каталог, але отримує 403 на створення, редагування та видалення:

![Покупець отримує 403](screenshots/09-rbac-403.png)

*Рисунок 8 - `GET /gadgets` без токена 200, а `POST`, `PATCH` і `DELETE` від імені `CUSTOMER` повертають 403 з повідомленням «Недостатньо прав для виконання операції».*

Після підвищення ролі до `STORE_MANAGER` той самий користувач успішно створює гаджет. У таблиці `users` видно роль і bcrypt-хеш із префіксом `$2b$10$`:

![Керівник створює гаджет](screenshots/10-rbac-201.png)

*Рисунок 9 - реєстрація керівника 201, зміна ролі в БД, вхід 200, створення гаджета 201 із брендом і характеристиками, ролі та хеші в таблиці `users`.*

Публічна реєстрація завжди створює `CUSTOMER`, тому для демонстрації роль підвищено прямим запитом до бази. У реальній системі цю дію виконував би адміністратор.

### Міграція таблиці користувачів

Схему змінено міграцією `AddUsers1796573188758`, а не через `synchronize`. Міграція створює enum-тип, таблицю `users`, унікальний індекс на email і первинний ключ, а `down` видаляє їх у зворотному порядку:

![Міграції](screenshots/07-migrations.png)

*Рисунок 10 - `npm run migration:show` показує три застосовані міграції, `\d users` - структуру таблиці, останній запит - історію в таблиці `migrations`.*

## Результати тестування

| № | Сценарій | Очікуваний результат | Фактичний результат |
|---|---|---|---|
| 1 | `POST /auth/register` з новим email | 201, роль `CUSTOMER`, без `passwordHash` | 201, у відповіді лише публічні поля |
| 2 | Повторна реєстрація того самого email | 409 | 409, «Користувач з таким email вже існує» |
| 3 | Пароль коротший за 6 символів | 400 | 400, «password має містити щонайменше 6 символів» |
| 4 | Некоректний email | 400 | 400, помилка валідації `@IsEmail` |
| 5 | `POST /auth/login` з правильним паролем | 200 і `accessToken` | 200, токен із `sub`, `email`, `role` |
| 6 | `POST /auth/login` з неправильним паролем | 401 | 401, «Невірні облікові дані» |
| 7 | `GET /auth/me` з токеном | 200 без `passwordHash` | 200, профіль покупця |
| 8 | `GET /auth/me` без токена або зі зіпсованим токеном | 401 | 401 |
| 9 | `GET /gadgets` і `GET /brands` без токена | 200 | 200, каталог доступний |
| 10 | `POST /gadgets` від `CUSTOMER` | 403 | 403, «Недостатньо прав для виконання операції» |
| 11 | `PATCH` і `DELETE /gadgets/:id` від `CUSTOMER` | 403 | 403 |
| 12 | `POST /gadgets` без токена | 401 | 401 |
| 13 | `POST /brands` і `POST /gadgets` від `STORE_MANAGER` | 201 | 201, зв'язки збережено |
| 14 | `DELETE /gadgets/:id` від `ADMIN` | 204 | 204 |

## Збірка та тести

```bash
npm run build
npm test
npm run test:e2e
```

![Збірка та модульні тести](screenshots/11-build-unit-tests.png)

*Рисунок 11 - `npm run build` без помилок, 16 модульних тестів у трьох файлах пройдено.*

![E2E-тести](screenshots/12-e2e-tests.png)

*Рисунок 12 - 22 e2e-тести у двох файлах пройдено на реальній PostgreSQL.*

Модульні тести покривають хешування та перевірку пароля, підпис токена, відсутність `passwordHash` у профілі, логіку `RolesGuard` і пропуск `@Public()` у `JwtAuthGuard`. E2E-тести перевіряють реєстрацію, дублікат email, валідацію, вхід, `GET /auth/me`, публічний каталог, 403 для покупця, 401 без токена, створення від керівника та видалення від адміністратора.

## Інструкція запуску

1. Запустити PostgreSQL:

```bash
docker compose -p lab9-nest up -d
docker compose -p lab9-nest ps
```

2. Встановити залежності:

```bash
npm install
```

3. Скопіювати `.env.example` у `.env` і задати власний `JWT_ACCESS_SECRET`:

```dotenv
DB_HOST=localhost
DB_PORT=5435
DB_USER=nest_user
DB_PASSWORD=nest_password
DB_NAME=store_db_lab9
PORT=3002
JWT_ACCESS_SECRET=change_me_to_a_long_random_string
```

4. Застосувати міграції:

```bash
npm run migration:run
```

5. Запустити застосунок:

```bash
npm run start:dev
```

Сервер працює на `http://localhost:3002`. Колекція запитів для REST Client міститься у `requests.http`: реєстрація, вхід, профіль, публічний каталог, 403 для покупця, створення від керівника.

6. Перевірити збірку та тести:

```bash
npm run build
npm test
npm run test:e2e
```

## API

| Метод | Шлях | Доступ | Призначення |
|---|---|---|---|
| `POST` | `/auth/register` | публічний | зареєструвати покупця |
| `POST` | `/auth/login` | публічний | отримати `accessToken` |
| `GET` | `/auth/me` | Bearer-токен | профіль поточного користувача |
| `GET` | `/gadgets` | публічний | пагінація, пошук, сортування, фільтр `feature` |
| `GET` | `/gadgets/:id` | публічний | гаджет із брендом і характеристиками |
| `POST` | `/gadgets` | `STORE_MANAGER`, `ADMIN` | створити гаджет |
| `PATCH` | `/gadgets/:id` | `STORE_MANAGER`, `ADMIN` | оновити гаджет |
| `PATCH` | `/gadgets/:id/restore` | `STORE_MANAGER`, `ADMIN` | відновити гаджет |
| `DELETE` | `/gadgets/:id` | `STORE_MANAGER`, `ADMIN` | м'яко видалити гаджет |
| `GET` | `/brands` | публічний | список брендів |
| `GET` | `/brands/:id` | публічний | бренд разом із гаджетами |
| `POST` | `/brands` | `STORE_MANAGER`, `ADMIN` | створити бренд |
| `DELETE` | `/brands/:id` | `STORE_MANAGER`, `ADMIN` | видалити бренд |
| `GET` | `/features` | публічний | список характеристик |
| `GET` | `/features/:id` | публічний | характеристика разом із гаджетами |
| `POST` | `/features` | `STORE_MANAGER`, `ADMIN` | створити характеристику |

## Висновки

Автентифікація в NestJS будується на трьох частинах: сервіс перевіряє облікові дані й підписує токен, стратегія Passport перевіряє підпис і термін дії, а guard вирішує, чи пропускати запит. Зберігання лише bcrypt-хешу з 10 раундами прибирає відкриті паролі з бази, а однакова відповідь 401 для невідомого email і неправильного пароля не розкриває наявність акаунта.

Глобальний `JwtAuthGuard` через `APP_GUARD` захищає всі маршрути за замовчуванням, тому новий контролер автоматично стає закритим. Декоратор `@Public()` точково відкриває потрібні маршрути, а порядок guard-ів гарантує, що `RolesGuard` отримує вже заповнений `req.user`.

Рольова модель відокремлює перегляд каталогу від його зміни: `CUSTOMER` бачить товари, але отримує 403 на будь-яку мутацію, тоді як `STORE_MANAGER` та `ADMIN` створюють і видаляють записи. Параметричний `@CurrentUser()` спрощує доступ до даних токена в контролерах, а міграція `AddUsers` зберігає схему відтворюваною на будь-якому середовищі.
