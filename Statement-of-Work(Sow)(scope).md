## f1-users

1. users should be able to login
1. users will be saved to db(signup)
1. users will auth with token
1. Only logged-in user can start game and become host

users : { username, age, password}

## f2-quizzes
  1. logged-user should be able to create quiz/ quizzes
  1. quiz will be saved to database 
  1. all quizzes will be accessible to authenticated users

quizzes : { name, [questions]}

questions: { question, [{option, isCorrect}] }

## f3-players
