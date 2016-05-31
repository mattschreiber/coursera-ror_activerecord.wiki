rails g scaffold Name field:type - creates model/view/controller/db migration

rails g model Model field:type

rails g controller Controller action1 action2 

rails g migration

rake db:migrate

http://guides.rubyonrails.org/command_line.html

***

Run bundle --without production if you can't install production gems locally (i.e. postgres gem)

***

• Use rake db:seed RAILS_ENV=test to execute the db/seed.rb against the test database.

• Use rails db -e test to access the test database.

• Use rails c test to use the Rails console to interact with the test database.

***


** Add Pagination Steps:

Gem - will_paginate

add line to controller .paginate(page: params[:page], per_page: #(ie 10)) 

Example from Books Controller, index action: 
@books = current_user.books.paginate(page: params[:page], per_page: 10)

add line to view (below results) <%= will_paginate @books %>
