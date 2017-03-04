https://www.rabbitmq.com/install-windows-manual.html
### Environment Variable that need to be updated
1. ERLANG_HOME = C:\my_drive\installation\erl7.3
1. RABBITMQ_SERVER = C:\my_drive\installation\rabbitmq_server-3.6.3
1. path= append ;%RABBITMQ_SERVER%\sbin;

* Install erlang [earland](http://www.erlang.org/downloads)
* Set ERLANG_HOME
* Install rabbitMQ Server Download [rabbitMQ Server](https://www.rabbitmq.com/install-windows-manual.html)
* Set RABBITMQ_SERVER And Path variable
* rabbitmq-plugins enable rabbitmq_management
* rabbitmq-server start
* [RabbitMQAdminConsolde](http://localhost:15672/#/)
* guest/guest