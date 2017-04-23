# Cucumber scenario

1. Наличие лендинга и проверка на его целостность

Given guest user
When i visit root_path
Then current url should be 'lifelog.com.ua'
And page should contain navbar link 'Главная'
And page should contain navbar link 'Новости'
And page should contain navbar link 'Репозиторий'
And page should contain navbar link 'О сайте'
And page should contain navbar link 'Контакты'
And page should contain navbar link 'EN'
And page should contain navbar link 'Вход'
And page should contain navbar link 'Регистрация'

And page should contain banner 'LifeLog'
And page should contain banner 'Сохраняйте все моменты своей жизни в Вашем персональном'
And page should contain banner button 'Зарегистрироваться'

And page should contain first container 'Будьте успешны и эффективны'
And page should contain first container 'LifeLog предоставит для Вас все необходимые средства и инструменты'

