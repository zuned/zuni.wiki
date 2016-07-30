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

<!-- create a bean which can send message to the ${exchange} -->
	`<rabbit:template id="jmsTemplate" connection-factory="connectionFactory"`
		`exchange="cacheExchange" />`

`<rabbit:fanout-exchange name="cacheExchange"`
		`durable="true" auto-delete="false">`
		`<rabbit:bindings>`
			`<rabbit:binding queue="cacheQueue"></rabbit:binding>`
		`</rabbit:bindings>`
	`</rabbit:fanout-exchange>`

<!-- Create PlanCacheQueue queue -->
	`<rabbit:queue id="cacheQueue">`
		`<rabbit:queue-arguments>`
			`<entry key="x-message-ttl">`
				`<value type="java.lang.Long">#{exchangeConfigDetailService.getValue('jms.rabbitMQ.message.retry.timeInMilliseconds')}`
				`</value>`
			`</entry>`
		`</rabbit:queue-arguments>`
	`</rabbit:queue>`

`<bean id="fileCenterJMSPublisher" class="com.event.jms.publisher.JMSPublisherImpl">`
		`<property name="messageConverter" ref="serializerMessageConverter"></property>`
	`</bean>`

	`<bean id="serializerMessageConverter"`
		`class="org.springframework.amqp.support.converter.SerializerMessageConverter">`
	`</bean>`

<!-- glue the listener and PlanCacheQueue to the container -->
	`	<rabbit:listener-container id="cacheListenerContainer"`
			`connection-factory="connectionFactory"`
			`auto-startup="#{exchangeConfigDetailService.getValue('jms.rabbitMQ.listener.auto.startUp')}">`
			`<rabbit:listener ref="planCacheListener" queues="cacheQueue" />`
		`</rabbit:listener-container>`

`<bean id="planCacheListener"`
			`class="com.event.jms.subscriber.PlanRateCacheUpdateSubscriber">`
			`<property name="messageConverter" ref="messageConverter"></property>`
		`</bean>`

`<bean id="messageConverter"`
		`class="org.springframework.amqp.support.converter.JsonMessageConverter">`
		`<property name="jsonObjectMapper" ref="jsonObjectMapper" />`
	`</bean>`
		
`<bean id="jsonObjectMapper" class="org.codehaus.jackson.map.ObjectMapper" />`



<pre>
package com.event.jms.subscriber;

`import org.slf4j.Logger;`
`import org.slf4j.LoggerFactory;`
`import org.springframework.amqp.core.Message;`
`import org.springframework.amqp.core.MessageListener;`
`import org.springframework.amqp.support.converter.MessageConverter;`
`import org.springframework.beans.factory.annotation.Autowired;`

`public class PlanRateCacheUpdateSubscriber implements  MessageListener {`
	`private static final Logger logger = LoggerFactory.getLogger(PlanRateCacheUpdateSubscriber.class);`
	`private MessageConverter messageConverter;`
	
	`@Override`
	`public void onMessage(Message message) {`
		`PlanRateCacheMessage cacheMessage = (PlanRateCacheMessage) messageConverter.fromMessage(message);`
`//DO Somthing`
	     `logger.info("Subscriber received message----->"+cacheMessage.toString());`
	`}`

	`public MessageConverter getMessageConverter() {`
		`return messageConverter;`
	`}`

	`public void setMessageConverter(MessageConverter messageConverter) {`
		`this.messageConverter = messageConverter;`
	`}`
`}`
</pre>
