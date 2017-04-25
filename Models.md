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
has_many :sub_categories, class_name: 'BlogCategory' # ancestry  
  
validates :title, presence: true, length: { in: 1..25 }  
validates :description, presence: true, length: { in: 1..220 }  

## BlogComment
belongs_to :user  
belongs_to :post  
has_many :replies, class_name: 'BlogComment' # ancestry  
  
validates :content, presence: true  

