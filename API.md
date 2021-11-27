The public API of the dashboard/DietPi system is exposed through a WebSocket connection to `your.IP:8088/ws`. Currently, it is meant to be used with the pages of the dashboard, and some of the terms used when sending messages back and forth reflect that. All the messages are in JSON. If login is enabled, you will need to get a token from `/login`, and use it in the `token` field with all communications.

## Statistics page
Send:
```json
{
  "page": "/"
}
```
Receive:
Repeating stream of statistics, coming approximately every second.
```json
{
  "cpu": 0.0,
  "ram": {
    "used": 0,
    "total": 0,
    "percent": 0.0
  },
  "swap": {
    "used": 0,
    "total": 0,
    "percent": 0.0
  },
  "disk": {
    "used": 0,
    "total": 0,
    "percent": 0.0
  },
  "network": {
    "sent": 0,
    "recieved": 0
  }
}
```
* cpu: percentage of CPU used
* ram/swap/disk:
  * used: used amount, in bytes
  * total: total amount, in bytes
  * percent: usage percent, used/total*100
* network:
  * sent: number of sent bytes
  * received: number of received bytes
