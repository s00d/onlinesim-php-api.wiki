# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetNumber.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->numbers()->method();

## get

Get new number for service

| Params.  | Default | Description |
|:--------:|:-------:| :----------:|
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |
| $country | 7  | country |
| $reject  | no | exclusion list |

***

## price

Get service price

| Params.  | Default | Description |
|:--------:|:-------:| :----------:|
| $country | 7  | country |
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |


***

## state

Get list number for service

| Params.  | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## stateOne

Get selected number for service

| Params.  | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## next

select next message

| Params.  | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## close

Close selected number for service

| Params.  | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## tariffs

List tariffs for number for service
