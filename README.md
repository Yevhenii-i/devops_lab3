# Lab 3 Api Documentation

API створено за допомогою AWS API Gateway (з використанням AWS SAM, в AWS CloudShell).

API доступне за посиланням: https://i2a69szr2k.execute-api.eu-north-1.amazonaws.com/Prod (але дане посилання без ендпойнту нічого передбаченого кодом не поверне)

Endpoint https://i2a69szr2k.execute-api.eu-north-1.amazonaws.com/Prod/hello викликає Lambda-функцію MyApiFunction, яка повертає JSON-відповідь.

Lambda має політику читання з бакету lab3-berezin-temp-bucket (але використання цій політиці не було придумано).

Трафік → API Gateway → Lambda → відповідь → клієнт.
