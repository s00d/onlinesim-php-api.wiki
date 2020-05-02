# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetForward.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->forward()->method();

## get [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#getcallnumberlist]])

Get new number for forward

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $forward_numbers  | no             | array with numbers |
| $service          | unlimited_sms  | unlimited_sms or forward_without_sms |
| $region           | all            | region |
| $reject           | no             | exclusion list |

***

## state [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#getstate17]])

Get list number for forward

| Params  | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## stateOne [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#getstate17]])

Get selected number for forward

| Params  | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |
| $msg_list | true | true - show all message, false show one message< need next method |
| $clean | true | if use msg_list===0 - false - display messages in a circle |

***

## next [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#setoperationrevise18]])

select next message

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## close [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#setoperationok19]])

closes the operation, after closing forwarding will be enabled

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## setEnable [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#setforwardstatusenable]])

Enable selected number for forward

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## forwardingList [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#forwardinglist]])

List active number for forward

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |
| $page | 1 | page number |
| $orderby | ASC | ASC or DESC |

## save [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#forwardingsave]])

Update selected number for forward

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |
| $auto| true | page number |
| $forward_number| no | array with numbers for forward |

## remove [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#forwardingremove]])

Close selected number for forward

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

## callList [docs]( [(docs)[https://onlinesim.ru/docs/api/ru#getcallnumberlist]])

History selected number for forward

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |
| $count| true | count in page |
| $page | 1 | page number |
| $orderby | ASC | ASC or DESC |