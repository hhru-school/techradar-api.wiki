### Exception structure
```json
{
    "message": "JWT expired at 2023-05-27T14:10:35Z. Current time: 2023-05-27T14:11:13Z, a difference of 38747 milliseconds.  Allowed clock skew: 0 milliseconds.",
    "status": "FORBIDDEN",
    "timestamp": "2023-05-27T14:11:13.747606300Z",
    "type": "UNAUTHORIZED"
}
``` 
### Description exception type:

#### BAD_CREDENTIALS - переданные логин и пароль не валидны
#### CONSTRAINT_VIOLATION - когда передается объект с не валидными полями или полем
#### ENTITY_EXISTS - при попытке сохранения сущности, которая должна быть уникальной  
#### NOT_FOUND - не найден сущность
#### PARAM - параметр запроса не валиден
#### UNIQUE - нарушается уникальность коллекций. На пример сохранение двух рингов с одинаковыми названиями или позициями.
#### UNAUTHORIZED - ошибки связанные с авторизацией
#### BASE - все остальные "типы ошибок", которые пока не понятно как классифицировать(мы про эти ошибки можем и не знать)