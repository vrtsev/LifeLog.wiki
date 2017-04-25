## BlogPost
belongs_to :user  
belongs_to :category, optional:true  
  
has_many :photos  
has_many :files  
has_many :text_blocks  
has_many :comments  
  
validates :title, :content, presence: true  

## BlogCategory
belongs_to :user

has_many :posts  