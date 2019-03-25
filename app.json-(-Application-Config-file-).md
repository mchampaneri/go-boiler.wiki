**app.json** is main config file for application. It contains details like name of database, email configurations, port configurations etc.


Sample config file,
```json
{
    "Env": "Dev",
    "AppName": "Go-Boiler",
    "AppUrl": "http://localhost",
    "Port": "8080",
    "ViewPath": "./views",
    "StoragePath": "./storage",
    "PublicPath": "./public",
    "database": {
        "DatabaseName": "Go-boiler",
        "Driver": "boltDB",
        "UserName": "-",
        "Password": "-"
    },
    "DatabaseHost": "-",
    "mail": {
        "Service": "-",
        "Domain": "-",
        "Key": "-",
        "PublicKey": "-",
        "APIKey": "-"
    }
}
```


* Env 
  * Available values are Prod / Dev   
  * For _"Dev" CSRF is false_
* AppName 
  * Name of App 
* AppUrl 
  * Web address of Application  _like : [author of go-boiler](https://www.mchampaneri.in)_
* Port 
  * Port through which you want to host your web app. _default is : "8080"._
* ViewPath 
  * Path to directory contain root for view files, _default is : "./views" Recommanded:don't change it._
* StoragePath 
  * Path to directory contain root for storage files, _default is : "./storage" Recommanded:don't change it._
* PublicPath 
  * Path to directory contain root for public files, _default is : "./public" Recommanded:don't change it._

* Database
   * DatabaseName
      * Name of database.
   * Driver
      * Database driver, currntly boltDB is only option.
   * UserName
      * Username of database credentials.
   * Password
      * Password of database credentials.
   * DatabaseHost
      * Host on which database is hosted.

* Mail
   * Service
      * Mail service provider.
   * Domain
      * Domain registerd with mail service.
   * Key
      * key of service provider
   * PublicKey
      * Public key of service provider
   * APIKey
      * Api key of service provider