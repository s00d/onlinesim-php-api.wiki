# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetNumber.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->numbers()->method();

## get

Get new number for service

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $service      | no             | https://onlinesim.ru/docs/api/ru#getnum |
| $country      | 7             | country |
| $reject       | no            | exclusion list |

***

## price

Get service price

***

## state

Get list number for service

***

## stateOne

Get selected number for service

***

## next

select next message

***

## close

Close selected number for service

***

## tariffs

List tariffs for number for service
