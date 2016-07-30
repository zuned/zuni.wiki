RabbitMQ Configuriaton

<!-- creates a rabbit connection factory with specified parameters -->
`	<rabbit:connection-factory id="connectionFactory"`
		`host="#{exchangeConfigDetailService.getValue('jms.rabbitMQ.hostname')}" `
		`username="#{exchangeConfigDetailService.getValue('jms.rabbitMQ.username')}" `
		`password="#{exchangeConfigDetailService.getValue('jms.rabbitMQ.password')}"`
		`port="#{exchangeConfigDetailService.getValue('jms.rabbitMQ.port')}" `
		`virtual-host="#{exchangeConfigDetailService.getValue('jms.rabbitMQ.virtualHost')}" />`


<!-- obtain admin rights to create the exchange -->
`	<rabbit:admin connection-factory="connectionFactory" />`

