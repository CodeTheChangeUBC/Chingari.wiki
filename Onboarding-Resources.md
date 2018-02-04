## Tutorials:
Learning Ruby? https://rubymonk.com/

Learning Rails? https://www.railstutorial.org/book/beginning

## Reference docs to keep open:
Ruby Standard Library: http://ruby-doc.org/core-2.5.0/Enumerable.html
(Starting with enumerable because you'll use this the most)

Rails-specific libraries: http://api.rubyonrails.org/

## Setup:
### Installing Ruby & Rails
`curl -L https://get.rvm.io | bash -s stable --auto-dotfiles --autolibs=enable --rails`
### Set your default Ruby version
`rvm --default use 2.5.0`
### Installing all libraries
`bundle install`

## Common commands:
### Update your libraries:
`bundle update && bundle install`

### run local copy of server
`rails s`

### interactive console
`rails c`

### run test suite
`rails test`

### run database migrations
` rails db:migrate`

### generate a new model
`rails g model <model_name>`

### generate a new controller
`rails g controller <controller_name>`

### generate a new migration
`rails g migration <migration_name>`


