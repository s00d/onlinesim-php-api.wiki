# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods
$data = (new OnlineSimApi(getenv('APIKEY')))->free()->method();

## countries

Get country list

***

## numbers

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## messages

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |