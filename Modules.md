# Модули

Модули - основа всего МяуБота. Они отвечают за специфичные для различных провайдеров действия, используя общий интерфейс. На данный момент существуют 4 модуля:

## База данных (Database)

Базы данных используются для хранения, чтения и обновления различных данных, на данный момент это только данные пользователей. Определение трейта следующее:

```rust
#[async_trait::async_trait]
pub trait DatabaseModule: Send + Sync + CreateAsync + Debug {
    async fn create_user(&self, user: UserModel) -> Res<()>;
    async fn get_users(&self) -> Res<Vec<UserModel>>;
}
```

## ИИ (Ai)

ИИ используется для генерации ежедневных сообщений пользователям бота. Определение трейта следующее:

```rust
#[async_trait::async_trait]
pub trait AiModule: Send + Sync + Create + Debug {
    async fn process(&self, weather: String) -> Res<String>;
}
```

Важно, что метод **process** используется для генерации ответа на основе **уже отформатированной** погоды.

## Погода (Weather)

Провайдер погоды используется для получения её для ежедневного сообщения и ИИ. Определение трейта следующее:

```rust
#[async_trait::async_trait]
pub trait WeatherModule: Send + Sync + Create + Debug {
    async fn get_weather(&self) -> Res<WeatherModel>;
}
```

Важно, что метод **get_weather** должен вернуть ошибку, если что-то пошло не так.

## Платформа (Platform)

Платформа используется для отправки сообщений пользователям, биндинга команд а также других, зависящих от платформ, функций. Определение трейта следующее:

```rust
pub type Handler = fn(UserModel) -> Pin<Box<dyn Future<Output = ()> + Send>>;

#[async_trait::async_trait]
pub trait PlatformModule: Send + Sync + Create + Debug {
    async fn run(self: Arc<Self>);
    async fn send_message(self: Arc<Self>, user: UserModel, msg: &str) -> Res<()>;
    async fn bind(self: Arc<Self>, cmd: &str, handler: Handler);
}
```

Важно, что тип **Handler** определяет сигнатуру функции, которая вызывается при отправке команды биндинга, а также, что в методы передаётся умный указатель `Arc` на объект, а не просто ссылка.
