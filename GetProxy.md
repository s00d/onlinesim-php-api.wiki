# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetProxy.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->proxy()->method();

## get

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $class    | days            | days or traffic |
| $type     | private         | proxy type  for days |
| $connect  | https           | connection type for days |
| $count    | 1               | days count  |
| $operator | any             | operator code |
| $country  | 7               | country |
| $city     | any             | city |
| $port_count | 1             | port count for muliport |
| $session    | true          | session for traffic |

***

## state

Get proxy list


| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $orderby   | no            | ASC or DESC |

***

## stateOne

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## changeIp

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## changeType

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | oreration tzid |

***

## setComment

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $comment   | no            | comment for proxy^ empty string for delete |