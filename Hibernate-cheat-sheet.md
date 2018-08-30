# Hibernate Assosiation
**Order has Many OrderItem**
## Unidirectional Many-to-One Association
<pre>
@Entity
public class OrderItem {
    @ManyToOne
    private Order order;
    …
}
</pre>
By default, Hibernate generates the name of the foreign key column based on the name of the relationship mapping attribute and the name of the primary key attribute.In this example, Hibernate would use a column with the name order_id to store the foreign key to the Order entity. If you want to use a different column, you need to define the foreign key column name with a @JoinColumn annotation. The example in the following code snippet tells Hibernate to use the column fk_order to store the foreign key.

### Unidirectional One-to-Many Association
<pre>
@Entity
public class Order {
    @OneToMany
    private List<OrderItem> items = new ArrayList<OrderItem>();
    …
}
</pre>
But this is most likely not the mapping you’re looking for because Hibernate uses an association table to map the relationship.If you want to avoid that, you need to use a @JoinColumn annotation to specify the foreign key column.
<pre>
@Entity
public class Order {
    @OneToMany
    @JoinColumn(name = “fk_order”)
    private List<OrderItem> items = new ArrayList<OrderItem>();
    …
}
</pre>
### Bidirectional One-to-Many Associations

<pre>
@Entity
public class OrderItem {
    @ManyToOne
    @JoinColumn(name = “fk_order”)
    private Order order;
    …
}

@Entity
public class Order {
    @OneToMany(mappedBy = “order”)
    private List<OrderItem> items = new ArrayList<OrderItem>();
    …
}
</pre>
## orphanRemoval flag
When a target entity in one-to-one or one-to-many relationship is removed from the relationship, it is often desirable to cascade the remove operation to the target entity. Such target entities are considered “orphans,” and the orphanRemoval attribute can be used to specify that orphaned entities should be removed. For example, if an order has many line items and one of them is removed from the order, the removed line item is considered an orphan. If orphanRemoval is set to true, the line item entity will be deleted when the line item is removed from the order.

The orphanRemoval attribute in @OneToMany and @oneToOne takes a Boolean value and is by default false.

The following example will cascade the remove operation to the orphaned customer entity when it is removed from the relationship:
<pre>
@OneToMany(mappedBy="customer", orphanRemoval="true")
public List<Order> getOrders() { ... }
</pre>