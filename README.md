# Банк вопросов для экзаменов

## Задача 1: Модель данных

Выполнил в формате Prisma ORM Schema:

```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model Exam {
  id        String    @id @default(cuid())
  name      String
  code      String    @unique
  sections  Section[]
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
}

model Section {
  id        String     @id @default(cuid())
  name      String
  order     Int
  examId    String
  exam      Exam       @relation(fields: [examId], references: [id], onDelete: Cascade)
  questions Question[]
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt

  @@unique([examId, order])
  @@index([examId])
}

enum QuestionType {
  MULTIPLE_CHOICE
  MULTIPLE_SELECT
  FREE_RESPONSE
  GRID_IN
}

enum Difficulty {
  EASY
  MEDIUM
  HARD
}

model Question {
  id            String       @id @default(cuid())
  text          String
  type          QuestionType
  difficulty    Difficulty
  sectionId     String
  section       Section      @relation(fields: [sectionId], references: [id], onDelete: Cascade)
  options       Option[]
  correctAnswer Json?        // Для FREE_RESPONSE/GRID_IN: {"answers":["paris"],"normalization":"lower_trim"}
  explanation   String?
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  @@index([sectionId])
  @@index([difficulty])
  @@index([type])
}

model Option {
  id         String   @id @default(cuid())
  text       String
  isCorrect  Boolean  @default(false)
  questionId String
  question   Question @relation(fields: [questionId], references: [id], onDelete: Cascade)
  order      Int

  @@unique([questionId, order])
  @@index([questionId])
}
```

**Допущения для MVP:**
- один вопрос принадлежит ровно одной секции (`sectionId`)
- `options` используются только для вопросов с выбором; для `FREE_RESPONSE/GRID_IN` варианты могут отсутствовать
- для `MULTIPLE_CHOICE` / `MULTIPLE_SELECT` `options` обязательны и должны содержать минимум 2 варианта
- объяснение показывается пользователю **после** проверки ответа (поэтому в выдаче случайных вопросов не отдаем)
## Задача 2: API эндпоинт

```http
GET /api/questions/random
```

**Входные параметры (query params):**

- `count` (required, number, 1-50) - количество вопросов
- `examId` (optional, string) - фильтр по экзамену
- `sectionId` (optional, string) - фильтр по секции
	если переданы оба (`examId` и `sectionId`), сервер проверяет, что секция принадлежит экзамену; если нет - ошибка
- `difficulty` (optional, enum: EASY|MEDIUM|HARD) - фильтр по сложности
- `type` (optional, enum: MULTIPLE_CHOICE|MULTIPLE_SELECT|FREE_RESPONSE|GRID_IN) - фильтр по типу

**Выходной формат**
- `200 OK` - запрос обработан, возвращаем **до `count`** вопросов (сколько нашлось по фильтрам)
```json
{
  "questions": [
    {
      "id": "clx123abc",
      "text": "A short passage describes an engineer who noticed that dust buildup reduces solar panel efficiency and then created a self-cleaning panel using a transparent conductive coating that repels dust when an electric current is applied. What is the main purpose of the passage?",
      "type": "MULTIPLE_CHOICE",
      "difficulty": "EASY",
      "section": {
        "id": "clx456def",
        "name": "Reading and Writing",
        "exam": {
          "id": "clx789ghi",
          "name": "SAT",
          "code": "SAT"
        }
      },
      "options": [
        {
          "id": "opt1",
          "text": "To describe the invention of a self-cleaning solar panel.",
          "order": 1
        },
        {
          "id": "opt2",
          "text": "To explain in general why dust reduces solar panel performance.",
          "order": 2
        },
        {
          "id": "opt3",
          "text": "To emphasize how expensive solar panel maintenance can be in dry regions.",
          "order": 3
        },
        {
          "id": "opt4",
          "text": "To discuss technical properties of conductive coatings broadly across different technologies.",
          "order": 4
        }
      ]
    }
  ],
  "requested": 10,
  "returned": 10
}
```

> Пример укорочен для читаемости. Показан 1 из `returned` вопросов.

**Примечание:** `isCorrect`, `correctAnswer` и `explanation` не возвращаются в этом эндпоинте. Они доступны только через отдельный эндпоинт проверки ответа (`POST /api/questions/check`) или в админке. Случайность не гарантируется между запросами (для воспроизводимости можно добавить seed-параметр).

**Обработка ошибок в вывод:**

- `400 Bad Request` - невалидные параметры (например, count > 50 или count < 1)
  ```json
  { "error": "count must be between 1 and 50" }
  ```

-  `400 Bad Request` - конфликт фильтров
```json
{ "error": "sectionId does not belong to examId" }
```

- `404 Not Found` - экзамен или секция не найдены
```json
{ "error": "Exam not found" }
```

```json
{ "error": "Section not found" }
```

- `200 OK` - если найдено меньше вопросов, чем запрошено, возвращаем сколько есть
  ```json
  {
    "questions": [...],
    "requested": 10,
    "returned": 3
  }
  ```

- `500 Internal Server Error` - ошибка базы данных или сервера
  ```json
  { "error": "Internal server error" }
  ```

## Задача 3: Комментарий

Выбрал иерархию Exam -> Section -> Question -> Option, потому что она напрямую повторяет структуру экзаменов и понятна без лишних объяснений. Вопрос хранит тип и сложность, а варианты вынесены отдельно - так удобно менять порядок и поддерживать single/multi choice. Объяснение держу прямо в Question, потому что в MVP почти всегда это один текст на один вопрос и лишняя сущность не даёт пользы. Для правильного ответа использую два подхода: для вопросов с выбором отмечаю правильные варианты флагом в Option, а для ввода ответа храню список допустимых значений в `correctAnswer` и простую нормализацию, это компромисс ради простоты MVP. Я сознательно не пытался жёстко зафиксировать правила вроде “ровно один правильный вариант” на уровне БД - это проще проверять в приложении и быстрее менять правила под разные экзамены. В эндпоинте выдачи вопросов не возвращаю правильные ответы и объяснения, чтобы не “сливать” ключи на клиент. В API предпочёл простое поведение: возвращаем до `count` вопросов (например: `GET /api/questions/random?count=10`), а если фильтр указывает на несуществующую сущность - отвечаем 404. Если проект вырастет, добавлю хранение ответов/прогресса и поиск по базе, а удаление заменю на soft delete, чтобы сохранить историю и аналитику.
