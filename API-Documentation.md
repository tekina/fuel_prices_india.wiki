# API Documentation

Base URL: `http://fuelpriceindia.herokuapp.com`

List of available APIs:

1. #### List cities  
    `GET /cities`  
    Lists all cities for which data is currently available  
    **Example:**  
      Sample endpoint: `GET cities`    
      Response: `{ "cities": ["Bengaluru", "Pune", "Delhi",...] }`

2. #### List fuel types  
    `GET /fuel_types`  
    Lists all supported fuel types  
    **Example:**  
      Sample endpoint: `GET /fuel_types`    
      Response: `{ "fuel_types": ["Petrol", "Diesel", "CNG"] }`

3. #### Fetch fuel prices   
    `GET /price?city={city_name}&fuel_type={fuel_type}`  
    Parameters:    
        `city_name`: any one city included in the `cities` API call (Required)  
        `fuel_type`: any one supported fuel type; if omitted, prices for all fuel types for that city shall be returned.  
    **Example 1:**  
      Sample endpoint: `GET /price?city=mumbai&fuel_type=petrol`    
      Response: `{ "city": "mumbai", "petrol": 76.7 }`  
    **Example 2:**  
      Sample endpoint: `GET /price?city=mumbai`    
      Response: `{ "city": "mumbai", "Petrol": 76.7, "Diesel": 59.95, "CNG": 43.45 }`  

### Note:   
    1. All prices are in INR, unless otherwise mentioned

#### Deprecation Notice

The following APIs are now deprecated and will be removed in a subsequent release:

1. `GET /main/city_list`
2. `GET /main/{city_name}/{fuel_type}/price`
