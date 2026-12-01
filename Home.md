Welcome to the Graduate-work wiki!
В данном проекте производится разработка backend части для сайта площадки продаж личных вещей пользователей. Fronend разработан заранее и представляет собой стандартный одностраничный сайт.
По заданию проекта производится разработка 

**Первый этап**
Внесённые исправления:
#
Файл
Исправление
1
AdController.java
@RequestParam → @RequestPart для DTO и файлов, добавлен consumes = MediaType.MULTIPART_FORM_DATA_VALUE
2
UserService.java
NPE при UserRole.valueOf(null) — добавлена проверка !isBlank()
3
LoginController.java
Реализована реальная аутентификация через AuthenticationManager
4
SecurityConfig.java
Добавлен httpBasic() для Basic Auth, /ads/me перемещён в authenticated()
5
MultipartConfig.java
Убран лишний @EnableWebMvc
6
CommentController.java
deleteComment теперь возвращает 204 No Content
7
ImageService.java
Добавлена валидация MIME-типа и расширения файла, метод deleteImage()
8
RegisterController.java
Убраны неиспользуемые импорты
9
AdService.java
Старое изображение удаляется при обновлении через imageService.deleteImage()
10
CreateOrUpdateAdRequest.java
Добавлен @NotBlank для description


**Второй этап**

Сводка изменений:
1. pom.xml — H2 заменён на PostgreSQL драйвер
2. application.yml — конфигурация DataSource:

jdbc:postgresql://localhost:5432/Graduate
org.postgresql.Driver
dialect: PostgreSQLDialect
3. Сущности (соответствуют DTO): | Сущность | Поля | |----------|------| | User | id, username, password, firstName, lastName, phone, role, image | | Ad | id, author(User), image, price, title, description | | Comment | id, author(User), ad(Ad), text, createdAt |
4. Созданы мапперы (mapper/):

UserMapper — User ↔ UserResponse
AdMapper — Ad ↔ AdResponse, ExtendedAdResponse
CommentMapper — Comment ↔ CommentResponse
5. Сервисы обновлены для использования мапперов через конструкторный инъект



**Третий этап **

Сводка изменений
1. SecurityConfig — аутентификация через БД:

UserDetailsService теперь использует UserRepository и бросает UsernameNotFoundException вместо возврата null
DaoAuthenticationProvider привязан к DB-based UserDetailsService
SecurityFilterChain настроен по уровням:

permitAll() — /register, /login, /v3/api-docs, /swagger-ui, публичный просмотр /ads, /ads/{id}, /ads/{adId}/comments
authenticated() — /ads/me, /users/me, /users/me/image, /users/set_password
anyRequest().authenticated() — защита остальных маршрутов
STATELESS сессия, Basic Auth
2. @PreAuthorize — авторизация на уровне сервисов: | Сервис | Метод | Правило | |--------|-------|---------| | UserService | register | permitAll() | | UserService | getUser, updateUser, updateUserImage, setPassword | isAuthenticated() | | AdService | getAllAds, getAd, getAdById | permitAll() | | AdService | addAd, updateAd, removeAd, updateAdImage, getAdsByUser | isAuthenticated() | | CommentService | getComments | permitAll() | | CommentService | addComment, updateComment, deleteComment | isAuthenticated() |
3. Проверка владения ресурсом (на уровне сервисов, где SecurityFilterChain не справляется):

AdService.updateAd/removeAd/updateAdImage — проверка ad.getAuthor().getId().equals(author.getId())
CommentService.updateComment/deleteComment — проверка comment.getAuthor().getId().equals(author.getId())
4. GlobalExceptionHandler — добавлен handler для AccessDeniedException (возвращает 403 Forbidden)

**Четвёртый этап**

Реализация работы с картинками
1. ImageController (/api/images): | Метод | Путь | Описание | |-------|------|----------| | POST | /api/images | Загрузка картинки (MultipartFile), возвращает filename | | GET | /api/images/{imageName} | Получение картинки по filename, отдаёт байты с правильным Content-Type | | DELETE | /api/images/{imageName} | Удаление картинки с диска |
2. ImageService:

storeImage(file) — валидация типа/расширения, сохранение в ./uploads/, возвращает filename
getResource(imageName) — отдаёт Resource для чтения файла
deleteImage(imageName) — удаляет файл с диска
3. Как фронтенд работает с картинками:
Сохранение:
POST /api/images
Content-Type: multipart/form-data
Body: { file: <binary image> }
Response: "a1b2c3d4-e5f6-7890-abcd-ef1234567890.jpg"
Получение
GET /api/images/a1b2c3d4-e5f6-7890-abcd-ef1234567890.jpg
Response: <image bytes> with Content-Type: image/jpeg
DTO поля image хранят filename (например a1b2c3d4-e5f6-7890-abcd-ef1234567890.jpg), фронтенд конкатенирует:
http://localhost:8080/api/images/{image}
Обновление картинок:

Объявление: PATCH /ads/{id}/image (AdController → AdService → ImageService)
Пользователь: PATCH /users/me/image (UserController → UserService → ImageService)
Старая картинка удаляется с диска при обновлении