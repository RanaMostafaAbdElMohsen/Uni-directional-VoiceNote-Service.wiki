**# This Wiki is to document API and Sample calls**

# APIs used 
- Referenced from Record RTC library
- Referenced RTC Multi connection library
- APIs to redirect html pages 
- APIs to interface with database


# Sample API Calls:

## Login Page to sign up as a Customer/Driver

```
https://localhost:3000/
```

## Initiate a new Connection & open /join a room

Initiate a new connection to link participants with initiator

```
https://localhost:3000/driver
https://localhost:3000/customer
```

## Find room id

Room id associated with journey

```
https://localhost:3000/customer/journey?Cairo-5thSettlement
```


## Find Journeys

Find all Journeys available for customers retrieved from database

```
https://localhost:3000/customer/journey/findjourneys
```


## Subscribe to a journey

Insert into database that customers subscribed to a specific journey

```
https://localhost:3000/customer/journey/subscribejourney
```

## Update Customer Status

Update that customer rode to specific trip change it to 1 if he rode
```
https://localhost:3000/customer/journey/updatecuststatus
```

