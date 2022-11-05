## Backend (Flask & MySQL)

### Setup
`sudo apt-get install python3-dev default-libmysqlclient-dev build-essential`

### Create virtual environment using `virtualenv`
`pip install virtualenv`

`virtualenv venv`

`source venv/bin/activate`

### Packages
Install using `pip install`
- `flask`
- `flask_cors`
- `flask_mysqldb`
- `mysqlclient`
- `flask_sqlalchemy`
- `pyjwt`

### Main file
`server.py`: This covers only user signup and login functionalities.

```
from flask import Flask
from flask import request
from flask_cors import CORS
from flask_mysqldb import MySQL
from flask_sqlalchemy import SQLAlchemy
import datetime
import time
import json
import jwt

app = Flask(__name__)
app.config['MYSQL_HOST'] = 'localhost'
app.config['MYSQL_USER'] = 'root'
app.config['MYSQL_PASSWORD'] = '#your_mysql_password'
app.config['MYSQL_DB'] = '#db_name'

db = SQLAlchemy()
app.config["SQLALCHEMY_DATABASE_URI"] = "mysql://root:#your_mysql_password@localhost/#db_name"
db.init_app(app)

CORS(app)
mysql = MySQL(app)

secret_key = "#your_seceret_key"

@app.route("/")
def home():
    return "Home"

# New User - Create Account
@app.route("/signup", methods=["POST"])
def userRegister():
    username = request.json["username"]
    email = request.json["email"]
    password = request.json["password"]
    fullname = request.json["fullname"]

    flag = False
    
    query = 'select username from users'

    data_raw = db.engine.execute(query)

    for user in data_raw:
        if username == user['username']:
            flag = True
            
    if flag:
        return json.dumps({
            "success": False, 
            "error": { 
                "fields": {
                    "username": "Username already exists"
                }
            }
        })

    else:
        cur = mysql.connection.cursor()
        cur.execute(''' INSERT INTO users(username, email, password, fullname) VALUES("%s", "%s", "%s", "%s"); ''' %(username, email, password, fullname))
        mysql.connection.commit()
        cur.close()

        return json.dumps({"success": True, "message": "Signup successful"})


# User - Login
@app.route("/login", methods=["POST"])
def userLogin():
    username = request.json["username"]
    password = request.json["password"]

    flag = False
    uname_found = False
    pword_matched = False
    user_data = {}
    
    query = 'select * from users'

    data_raw = db.engine.execute(query)

    if username and password:
        for user in data_raw:
            if username == user['username']:
                uname_found = True
                if password == user['password']:
                    pword_matched = True
                    flag = True
                    
                    data = {}
                    data["id"] = user["id"]
                    data["username"] = user["username"]
                    data["email"] = user["email"]
                    data["fullname"] = user["fullname"]
                    
                    user_data = data
    
    if flag:
        user_data['expiry'] = str(datetime.datetime.now() + datetime.timedelta(days=1))
        token = jwt.encode(user_data, secret_key, algorithm="HS256")
        user_data['token'] = str(token)
        
        return json.dumps({"success": True, "data": user_data, "message": "Login successful"})
    else:
        resp = {
            "success": False,
            "message": "Login failed"
        }
        
        error = {}
        fields = {}
        if not uname_found:
            fields['username'] = "Username not found"
        elif not pword_matched:
            fields['password'] = "Wrong password"
        
        error['fields'] = fields
        resp['error'] = error
            
        return json.dumps(resp)
    
```