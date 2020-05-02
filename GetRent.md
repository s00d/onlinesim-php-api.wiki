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

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## extend

Extend user number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $days   | 1            | days count |

***

## portReload

Reload selected port

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## tariffs

Rent tariffs

***

## close

Close selected number

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |