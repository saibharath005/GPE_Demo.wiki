Welcome to the GPE_Demo wiki!

# Create User API JS

```
var settings = {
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
});
```


# Login API

```
var settings = {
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
});
```

### Response
```
{
    "response": "User Login Successful"
}
```

# Fetch Products Info API

```
var settings = {
  "url": "http://20.98.64.154:8080/api/products",
  "method": "GET",
  "timeout": 0,
  "headers": {
    "accept": "application/json"
  },
};

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### Response
```
{"data":{"products":[{"PRODUCT_ID":1,"PRODUCT_IDENTIFIER":"BGD1","VENDOR_ID":1,"PRODUCT_NAME":"Britannia Good Day","PRODUCT_DESCRIPTION":"Biscuit","BRAND":"Britannia ","CATEGORY":"Food","SUB_CATEGORY":"Snacks"}]}}
```


# Fetch Prices Info API

```
var settings = {
  "url": "http://20.98.64.154:8080/api/prices",
  "method": "GET",
  "timeout": 0,
  "headers": {
    "accept": "application/json"
  },
};

$.ajax(settings).done(function (response) {
  console.log(response);
});
```

### Response
```
{"data":{"prices":[{"PRODUCT_ID":1,"VENDOR_ID":1,"PRODUCT_NAME":"Britannia Good Day","AMAZON_PRICE":40.2,"FLIPKART_PRICE":40.0,"ALIBABA_PRICE":38.0,"SNAPDEAL_PRICE":41.0}]}}
```
