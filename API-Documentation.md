# API Documentation

Base URL: `http://fuelpriceindia.herokuapp.com`

List of available APIs:

1. #### List cities  
    `GET /cities`  
    Lists all cities for which data is currently available  
    **Example:**  
      Sample endpoint: `GET cities`    
      Response: `{ "cities": ["Bangalore", "Pune", "New Delhi",...] }`

2. #### List fuel types  
    `GET /fuel_types`  
    Lists all supported fuel types  
    **Example:**  
      Sample endpoint: `GET /fuel_types`    
      Response: `{ "fuel_types": ["petrol", "diesel"] }`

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
      Response: `{ "city": "mumbai", "petrol": 76.7, "diesel": 59.95 }`  

### Note:   
    1. All prices are in INR, unless otherwise mentioned