# Cucumber scenario

1. Наличие лендинга и проверка на его целостность

Given guest user
When i visit root_path
Then current url should be 'lifelog.com.ua'
And page should contain navbar link 'Главная'
And page should contain navbar link 'Главная'
And page should contain navbar link 'Главная'
And page should contain navbar link 'Главная'
And page should contain navbar link 'Главная'