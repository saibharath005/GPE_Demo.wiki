Welcome to the GPE_Demo wiki!

# Create User API JS

`var settings = {
  "url": "http://20.98.64.154:8080/api/createuser",
  "method": "POST",
  "timeout": 0,
  "headers": {
    "accept": "application/json",
    "Content-Type": "application/json"
  },
  "data": JSON.stringify({"email":"sample@demo.com","password":"Test@123","confirm_password":"Test@123"}),
};

$.ajax(settings).done(function (response) {
  console.log(response);
});`


# Login API

`var settings = {
  "url": "http://20.98.64.154:8080/api/login",
  "method": "POST",
  "timeout": 0,
  "headers": {
    "accept": "application/json",
    "Content-Type": "application/json"
  },
  "data": JSON.stringify({"email":"sample@demo.com","password":"Test@123"}),
};

$.ajax(settings).done(function (response) {
  console.log(response);
});`

# Fetch Products Info API

`var settings = {
  "url": "http://20.98.64.154:8080/api/products",
  "method": "GET",
  "timeout": 0,
  "headers": {
    "accept": "application/json"
  },
};

$.ajax(settings).done(function (response) {
  console.log(response);
});`

# Fetch Prices Info API

`var settings = {
  "url": "http://20.98.64.154:8080/api/prices",
  "method": "GET",
  "timeout": 0,
  "headers": {
    "accept": "application/json"
  },
};

$.ajax(settings).done(function (response) {
  console.log(response);
});`