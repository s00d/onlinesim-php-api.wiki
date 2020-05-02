# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetForward.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->forward()->method();

## get

Get new number for forward

| Params        | Default       | Description    |
| ------------- |:-------------:| :-------------:|
| $forward_numbers      | no             | array with numbers |
| $service      | unlimited_sms             | unlimited_sms or forward_without_sms |
| $region     | all             | region |
| $reject       | no            | exclusion list |

***

## state

Get list number for forward

***

## stateOne

Get selected number for forward

***

## next

select next message

***

## close

closes the operation, after closing forwarding will be enabled

***

## setEnable

Enable selected number for forward

***

## forwardingList

List active number for forward

## save

Update selected number for forward

## remove

Close selected number for forward

## callList

History selected number for forward