Welcome to the GameGuru User Manual!

The first step to using our application is the installation and setup of the frontend, backend, and chatbot. The first step is to clone the git repo into a folder. Once inside, navigate to the frontend/gamegurureact folder in a terminal, and type in npm start to setup the frontend. For the backend, navigate to the backend folder in a terminal, and run the following commands:

  pip install pipenv
  pipenv shell
  pipenv install django
  pipenv install django-cors-headers djangorestframework
  cd backend
  python manage.py runserver 

To access Django database:

  server on (https://localhost:8000/)

  https://localhost:8000/admin -> admin login -> username: gameguru, email: mgduran@ucla.edu, password: djangogame