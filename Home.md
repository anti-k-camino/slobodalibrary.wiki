##Welcome to the slobodalibrary wiki!
* To run the application just clone repo 
   `bundle `
   ` rake db:create && rake db:migrate`
   `rails server``
* The test suit is incomplete, to run existing tests print rspec spec, webkit is set as a driver, database-cleaner is configured to support ordinary and js strategies
* To deploy on heroku
     * create heroku app
     * git push heroku master
     * heroku config:set AWS_ACCESS_KEY_ID=xxx AWS_SECRET_ACCESS_KEY=yyy
     * heroku config:set S3_BUCKET_NAME=appname-assets
     * heroku rake db:create && rake db:migrate
* Existinig application is running http://slobodalibrary.herokuapp.com/
  * devise confirmation is disabled, feel free to registrate without mailing
  * admin credentials: admin@gmail.com password: 123123
  * to set more admin users registrate a new user 
    * run `heroku run rails c`
    * u = User.last or User.where("name = ?", 'Your Nmae')
    * u.update(admin: true)
  * if admin is set to true you wil be redirected to admindash board automatically





