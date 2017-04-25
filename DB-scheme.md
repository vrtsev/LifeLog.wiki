## table 'users'
name:string  
status:string  
photo:string  
subscription:boolean  # Отключение\включение того, чтобы на твои обновления подписывались

***
## table 'blog_posts'
title:string    
content:text  
supplemented:boolean, default: true # пометка 'Обновлен'  
pinned:boolean, default: false # пометка 'Закреплен'  
visible:boolean, default: true # возможность скрыть пост  
commenting:boolean, default: true # включение\отключение комментариев  
category_id:integer  
user_id:integer  

## table 'category_posts'
title:string  
description:text  
color:integer, default: 0 # enum in rails  
user_id:integer  

***

