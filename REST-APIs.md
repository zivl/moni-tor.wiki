GET testInitData - initialized a queue with a few more patients that chairs

GET /queue - retrieves the entire queue in proper order

GET /queue/status - get indication whether there is an available spot

POST /queue - adds a new user to the queue. will return the new user. if there is a noticationTime - it means that there is room and that the timer has started. otherwise, the user will have to wait for the notication

DELETE /queue/:id - removes the user (both queue and timer if needed)

PUT /queue/up/:id - move user one place up in queue. Returns entire queue.

PUT /queue/down/:id - move user one place downin queue. Returns entire queue.

PUT /queue/top/:id - move user to the top of the queue. Returns entire queue.

PUT/queue/notify - notify the first user that has not been called yet from the queue. returns entire queue

PUT /queue/config - update the following settings: numberOfMonitors/ notificationTimeoutInMinutes