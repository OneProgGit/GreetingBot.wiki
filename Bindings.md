# Биндинг команд бота
Часто нужно не только, чтобы бот сам присылал вам сообщение, но и чтобы вы могли прислать определённую команду и получить ответ. В МяуБоте для этого используются биндинги. Биндинги принимают строку с названием команды и замыкание, принимающее пользователя и возвращающее функцию, которая будет выполняться, когда команда получена. Функция должна быть обязательно асинхронной (`async`). Давайте, например, забиндим команду `/help`:
```rust
PLATFORM
    .get()
    .expect("Failed to get platform instance")
    .bind("/help", |user: UserModel| Box::pin(handle_help(user)))
    .await;
```
И давайте создадим простую функцию `handle_help`:
```rust
async fn handle_help(user: UserModel) {
    PLATFORM
        .get()
        .expect("Failed to get platform instance")
        .clone()
        .send_message(user, "Помощь!")
        .await
        .expect("Failed to send message");
}
```
Результат:
<img width="1237" height="135" alt="image" src="https://github.com/user-attachments/assets/ed161432-3da7-43fd-ab0b-0a85c1bf0089" />