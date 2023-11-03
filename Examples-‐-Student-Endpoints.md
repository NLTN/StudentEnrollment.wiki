## Get available classes

**Request**
```bash
curl --location 'http://localhost:5000/api/classes/available/' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTczODU4LCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.QTSnbCeJyzGuVxr08yeltZVDasQKR6iXPPIDDHgVaPQ5HxFWZrph_pRonyM1yF-UfNQX0QDWWOWn6Pb10Eb_16FYisicl0KlwuUSungFJMxD-5K-zWKT8Msu1vNyF5cvWlrauk1Rf-69-G_3n7GtRAmpBphzoD7cQcUavxqVs47nYqeBmGP8fTruNYuNi8BXbNY8Pec-QM8iP50SgkrtJfbQU-2j5hVBPsZpYypb39YWRIz_ZCZvf7X8ZSVPpJvMi4uu7GFlxChQ5reXyZSiQYyu_vvJXpUo2AIC1OOauGUWd8AFM7ZhQxmo3Xa6Bj16dtEUHqxWm7LdZVm3dga26w'
```

**Response**
```json
{
    "classes": [
        {
            "academic_year": 2024,
            "course_num": 101,
            "course_start_date": "2024-01-31",
            "dept_code": "PHRN",
            "enrollment_end": "2024-02-15 17:00:00",
            "enrollment_start": "2023-10-01 09:00:00",
            "id": 16,
            "instructor_id": 9,
            "room_capacity": 20,
            "room_num": 501,
            "section_no": 2,
            "semester": "SP"
        }
    ]
}
```


## Title

**Request**
```bash
curl --location 'https://449gateway.learncs.io/api/classes/2/waitlist' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTczODU4LCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.QTSnbCeJyzGuVxr08yeltZVDasQKR6iXPPIDDHgVaPQ5HxFWZrph_pRonyM1yF-UfNQX0QDWWOWn6Pb10Eb_16FYisicl0KlwuUSungFJMxD-5K-zWKT8Msu1vNyF5cvWlrauk1Rf-69-G_3n7GtRAmpBphzoD7cQcUavxqVs47nYqeBmGP8fTruNYuNi8BXbNY8Pec-QM8iP50SgkrtJfbQU-2j5hVBPsZpYypb39YWRIz_ZCZvf7X8ZSVPpJvMi4uu7GFlxChQ5reXyZSiQYyu_vvJXpUo2AIC1OOauGUWd8AFM7ZhQxmo3Xa6Bj16dtEUHqxWm7LdZVm3dga26w'
```

**Response**
```json
{
    "students": [
        {
            "first_name": "Tariq",
            "id": 65123456,
            "last_name": "Aziz",
            "waitlist_date": "2023-08-28 09:00:00"
        },
        {
            "first_name": "Takashi",
            "id": 73123456,
            "last_name": "Nakagawa",
            "waitlist_date": "2023-08-28 10:00:00"
        },
        {
            "first_name": "Ying",
            "id": 76123456,
            "last_name": "Wu",
            "waitlist_date": "2023-08-28 11:30:00"
        },
        {
            "first_name": "Hiroshi",
            "id": 68123456,
            "last_name": "Sato",
            "waitlist_date": "2023-08-29 09:40:00"
        },
        {
            "first_name": "Rahul",
            "id": 85123456,
            "last_name": "Malik",
            "waitlist_date": "2023-08-29 09:50:00"
        }
    ]
}
```

## Get the current position in the waiting list

**Request**
```bash
curl --location 'https://449gateway.learncs.io/api/waitlist/17/position' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTczODU4LCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.QTSnbCeJyzGuVxr08yeltZVDasQKR6iXPPIDDHgVaPQ5HxFWZrph_pRonyM1yF-UfNQX0QDWWOWn6Pb10Eb_16FYisicl0KlwuUSungFJMxD-5K-zWKT8Msu1vNyF5cvWlrauk1Rf-69-G_3n7GtRAmpBphzoD7cQcUavxqVs47nYqeBmGP8fTruNYuNi8BXbNY8Pec-QM8iP50SgkrtJfbQU-2j5hVBPsZpYypb39YWRIz_ZCZvf7X8ZSVPpJvMi4uu7GFlxChQ5reXyZSiQYyu_vvJXpUo2AIC1OOauGUWd8AFM7ZhQxmo3Xa6Bj16dtEUHqxWm7LdZVm3dga26w'
```

**Response**
```json
{
    "position": 1
}
```

## Student enrolls in a class.

**Request**
```bash
curl --location 'https://449gateway.learncs.io/api/enrollment/' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTczODU4LCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.QTSnbCeJyzGuVxr08yeltZVDasQKR6iXPPIDDHgVaPQ5HxFWZrph_pRonyM1yF-UfNQX0QDWWOWn6Pb10Eb_16FYisicl0KlwuUSungFJMxD-5K-zWKT8Msu1vNyF5cvWlrauk1Rf-69-G_3n7GtRAmpBphzoD7cQcUavxqVs47nYqeBmGP8fTruNYuNi8BXbNY8Pec-QM8iP50SgkrtJfbQU-2j5hVBPsZpYypb39YWRIz_ZCZvf7X8ZSVPpJvMi4uu7GFlxChQ5reXyZSiQYyu_vvJXpUo2AIC1OOauGUWd8AFM7ZhQxmo3Xa6Bj16dtEUHqxWm7LdZVm3dga26w' \
--data '{
    "class_id": 16
}'
```

**Response**
```json
{
    "detail": "success"
}
```

## Student drops himself/herself from a class.

**Request**
```bash
curl --location --request DELETE 'https://449gateway.learncs.io/api/enrollment/16/' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTczODU4LCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjIiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbiJ9.QTSnbCeJyzGuVxr08yeltZVDasQKR6iXPPIDDHgVaPQ5HxFWZrph_pRonyM1yF-UfNQX0QDWWOWn6Pb10Eb_16FYisicl0KlwuUSungFJMxD-5K-zWKT8Msu1vNyF5cvWlrauk1Rf-69-G_3n7GtRAmpBphzoD7cQcUavxqVs47nYqeBmGP8fTruNYuNi8BXbNY8Pec-QM8iP50SgkrtJfbQU-2j5hVBPsZpYypb39YWRIz_ZCZvf7X8ZSVPpJvMi4uu7GFlxChQ5reXyZSiQYyu_vvJXpUo2AIC1OOauGUWd8AFM7ZhQxmo3Xa6Bj16dtEUHqxWm7LdZVm3dga26w'
```

**Response**
```json
{
    "detail": "Item deleted successfully"
}
```

## Student removes himself/herself from a waitlist

**Request**
```bash
curl --location --request DELETE 'https://449gateway.learncs.io/api/waitlist/17/' \
--header 'Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6ImFjY2Vzcy10b2tlbi1rZXkifQ.eyJhdWQiOiJrcmFrZW5kLmxvY2FsLmdkIiwiZXhwIjoxNjk4OTc0ODUzLCJmaXJzdF9uYW1lIjoiTmF0aGFuIiwiaXNzIjoiYXV0aC5sb2NhbC5nZCIsImp0aSI6IjMiLCJsYXN0X25hbWUiOiJOZ3V5ZW4iLCJyb2xlcyI6WyJTdHVkZW50IiwiSW5zdHJ1Y3RvciIsIlJlZ2lzdHJhIl0sInN1YiI6Im5hdGhhbjMifQ.BCawjw_a0Xo6vn5ZdXBBnxmF94OIHt_Uxe503yfeUEzGNlnJ6-KVXyoqpFjyA-LJOb2Lx4jPe9erGJxvA79zvicJo1kcJyRqW_z50Yh-T-WOzCkVvbjX6yb_GkiQbQzak5cvKtQdMt1qrtqrEdqVxosxHvaLbj9sqaUm91WYy1tvv9dtX6f7iqdtPgjFVKJPFzVk-MQ_CbiSiCPybOlaBwMnOmXy1iZp5OqS1JF-LsKysMDesNQjaUvaWLoNpe0UCkJe8q36I3Gcl4MJABdsqP18QhZiG9L3eMOZq38FBx1pu7TONYJkHuJ2ALhy_N-D7DhDyO533GkjhEwqL6adGA'
```

**Response**
```json
{
    "detail": "Item deleted successfully"
}
```