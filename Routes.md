```
root 'welcome#index'

namespace :locale do
  #Publications
  namespace 'profile' do
    resources :blog_posts, only: [:index, :show] do
      ?resources :histories?
      resources :comments, except: :show do
        resources :votes, only: [:create, :destroy]
      end
    end
    resources :categories, only: :show
    resource :search, only: :show
    resources :subscriptions, only: [:create, :destroy]
    resources :tags, only: :show
  end

  resources :blog_posts do
    ?resources :histories?
    resources :comments, except: :show do
      resources :votes, only: [:create, :destroy]
    end
  end
  resources :categories, except: :index

  #Diary
  resources :diary_posts do
    resources :comments, except: :show
  end
  resources :categories, except: :index

  #Goals
  resource :goals do
   resource :subgoals
   resource :actions, except: :show
   resource :tasks, except: :show do
     resource :subtasks
   end
  end
  resource :categories
  
  #Shared 
  resource :search, only: :show
  resources :tags, only: [:show, :create]
end
```