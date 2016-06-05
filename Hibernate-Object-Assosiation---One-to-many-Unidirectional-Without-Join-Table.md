<p>A unidirectional one to many using a foreign key column in the owned entity is not that common and not really recommended. We strongly advise you to use a join table for this kind of association (as explained in the next section). This kind of association is described through a @JoinColumn</p>
<pre>
@Entity
public class Customer implements Serializable {
    @OneToMany(cascade=CascadeType.ALL, fetch=FetchType.EAGER)
    @JoinColumn(name="CUST_ID")
    public Set<Ticket> getTickets() {
    ...
}

@Entity
public class Ticket implements Serializable {
    @Column(name="CUST_ID")
    private Long cutomerId;
    ... //no bidir
}         
</pre>

<p>Now to save entity :: </p>
<pre>
customer.setTickets(null);
customerRepository.save(customer);
customer.setTickets(Lists.newArrayList(new Ticket(), new Ticket ()));
customer.getTickets().forEach(ticket->{
ticket.setCustomerId(customer.getId());
});
ticketRepository.save(customer.getTickets());
</pre>

[Hibernate tutorial](http://docs.jboss.org/hibernate/stable/annotations/reference/en/html_single/#entity-mapping-association-collections)
[StackRefernce](http://stackoverflow.com/questions/27885302/onetomany-unidirectional-mapping-in-hibernate-issue-setting-foreign-key-in-refe)