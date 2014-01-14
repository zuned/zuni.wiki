<strong>Step 1:</strong> Make your service ApplicationEventPublisherAware by implementing it <pre>org.springframework.context.ApplicationEventPublisherAware</pre>.<br/>
<strong>Step 2:</strong> add unimplemented method.<br/><br/>
<pre>
   private ApplicationEventPublisher applicationEventPublisher;
   @Override
   public void setApplicationEventPublisher( ApplicationEventPublisher applicationEventPublisher) {
	this.applicationEventPublisher = applicationEventPublisher;
   }
</pre>
<strong>Step 3:</strong> Create Event to be notify .<br/>
<pre>
public class CreationPublishEvent extends  org.springframework.context.ApplicationEvent {
	private static final long serialVersionUID = 1L;
	public CreationPublishEvent (String eventId) {
		super(eventId);
	}
}
</pre>

<strong>Step 4:</strong> Create Event to be Listener.<br/>

<pre>
@Component
public class CreationPublishEventListener implements ApplicationListener<CreationPublishEvent> {
 	private static Logger logger = LoggerFactory.getLogger(CreationPublishEventListener.class);
	@Override
	public void onApplicationEvent(CreationPublishEventevent) {
		//TODO
	}
}
</pre>


<strong>Step 4:</strong> By default it synchronous and to make asynchronous we need create bean with name <strong>applicationEventMulticaster</strong> <br/>

 >   < bean id="applicationEventMulticaster"
>         class="org.springframework.context.event.SimpleApplicationEventMulticaster" ><br/>
>         < property name="taskExecutor" ><br/>
>             < bean class="org.springframework.core.task.SimpleAsyncTaskExecutor" ><br/>
>                 </ bean ><br/>
>         </ property ><br/>
>     </ bean ><br/>

Zuned