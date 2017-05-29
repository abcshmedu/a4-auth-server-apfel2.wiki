This page includes same examples you can test with "Postman".

Link to the Authorization-Server:
https://jularo.herokuapp.com/shareit

Link to the Resource-Server:
https://soft-arch-lab4-shareit-oauth.herokuapp.com/shareit

#### 1. Display form for user input:
HTTP-Verb: GET<br />
URL: https://jularo.herokuapp.com/shareit/users/login<br />

#### 2. Generating Tokens:
HTTP-Verb: POST<br />
URL: https://jularo.herokuapp.com/shareit/users/login<br />
JSON-DATA:
```
{
    "username": "Hannah",
    "password": "Nana"
}
```


#### 3. Requesting Data:

##### 3.1 add a book
HTTP-Verb: POST<br />
URL: https://soft-arch-lab4-shareit-oauth.herokuapp.com/shareit/media/books?token={YOUR_TOKEN}<br />
JSON-DATA:
```
{
    "title": "Title of the book",
    "author": "any author",
    "isbn": "9783866801929"
}
```

##### 3.2 get all books
HTTP-Verb: GET<br />
URL: https://soft-arch-lab4-shareit-oauth.herokuapp.com/shareit/media/books?token={YOUR_TOKEN}