# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetRent.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->rent()->method();

## get

Get new rent number

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $country      | 7             | country |
| $days         | 1             | count rent days |
| $extension   | false.         | auto extension |

***

## state

Get numbers list

***

## stateOne

Get selected number

***

## extend

Extend user number

***

## portReload

Reload selected port

***

## tariffs

Rent tariffs

***

## close

Close selected number