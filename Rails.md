### new rails project
`$ rails new app_name`

### rails mongo turbo
```
rails new turbo_demo --skip-bundle --skip-active-record --skip-test --skip-system-test && cd turbo_demo
bundle add mongoid
rails g mongoid:config
rails g scaffold post title:string content:text
rails importmap:install # to use turbo
rails turbo:install # to configure turbo
rails s
```

### multiple checkbox select
```bash
rails g model model_name myCheckbox:text
# or
rails g migration AddSelectAndCheckbox2ToArticle myCheckbox:text
rake db_migrate
```

### rails activerecord datatypes
```

    :primary_key
    :string
    :text
    :integer
    :bigint
    :float
    :decimal
    :numeric
    :datetime
    :time
    :date
    :binary
    :boolean
```

`new.html.erb`
```erb
<div>
    <%= form.label :myCheckbox, "Male" %>
    <%= form.check_box :myCheckbox,{multiple: true},"Male", nil  %>
    <%= form.label :myCheckbox, "Female" %>
    <%= form.check_box :myCheckbox,{multiple: true},"Female", nil  %>
  </div>
```
`checkbox_controller.rb`
```ruby
def new
    @article = Article.new
  end

  def create
    @article = Article.new(article_params)

    if @article.save
      redirect_to @article
    else
      render :new, status: :unprocessable_entity
    end
  end
private
    def article_params
      params.require(:article).permit(:title, :body, :mySelect, myCheckbox: [])
    end
```
`model`
```
...
serialize :myCheckbox, Array
...
```
## Links
https://guides.rubyonrails.org/getting_started.html