Файлы хранятся в отдельном хранилище. У каждого файла есть file_id, который представляет из себя SHA1 хеш содержимого файла + расширение файла при сохранении. Тем самым мы имеем content addresable storage, в котором нет дублирования информации.

:information_source: Подобным образом работает система контроля версий git.

Биографии хранят в себе file_id приложенных файлов.

Доступ к хранилищу файлов по пути `/files`.

# Загрузка файла в хранилище

Для загрузки файла нужно отправить `POST` запрос на `/files`. Данные следует отправлять в формате `multipart/form-data`, при желании кроме файла можно передать имя автора `author` (или api проставит логин пользователя) и дополнительную информацию `add_info`. [Swagger UI](Swagger_ui) умеет отправлять файлы в api, так что при необходимости можно [подсмотреть](Swagger_ui#%D0%9A%D0%B0%D0%BA-%D0%BF%D0%BE%D0%B4%D1%81%D0%BC%D0%BE%D1%82%D1%80%D0%B5%D1%82%D1%8C-%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2).

В случае успеха получаем `HTTP 201 CREATED`
```json
{
  "file_id": "773b2aef65fe337275fa3086c68ece284a079ba8.txt",
  "name": "python-courses.txt",
  "media_type": "text/plain",
  "size": 248,
  "author": "writer",
  "updated": "2021-03-27T00:42:16.213585+00:00",
  "success": true
}
```


Если файл с таким содержимым уже есть в хранилище, получим `HTTP 409 CONFLICT`:
```json
{
  "success": false,
  "http_status_code": 409,
  "message": "File python-courses.txt already exists in storage by id=773b2aef65fe337275fa3086c68ece284a079ba8.txt",
  "exception_type": "FileAlreadyExistsError",
  "details": {
    "file_id": "773b2aef65fe337275fa3086c68ece284a079ba8.txt"
  }
}
```

`details.fild_id` позволяет получить file_id уже существующего файла.

# Получение информации о файле

Получить информацию о файле можно по его `file_id` запросом `GET` `/files/{file_id}`.

# Получение содержимого файла

Скачать содержимое файла можно запросом `GET` `/files/{file_id}/content`
