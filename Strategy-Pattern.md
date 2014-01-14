<p><strong>Strategy pattern</strong> is one of the <strong>behavioral design pattern</strong>. Strategy pattern is used when we have multiple algorithm for a specific task and client decides the actual implementation to be used at runtime.</p>
<p>Strategy pattern is also known as <strong>Policy Pattern</strong>. We defines multiple algorithms and let client application pass the algorithm to be used as a parameter. One of the best example of this pattern is <code>Collections.sort()</code> method that takes Comparator parameter. Based on the different implementations of Comparator interfaces, the Objects are getting sorted in different ways, check this post for sorting objects in java using Java Comparable and Comparator.</p>
<p>For our example, we will try to implement a simple Shopping Cart where we have two payment strategies &ndash; using Credit Card or using PayPal.</p>
<p>First of all we will create the interface for our strategy, in our case to pay the amount passed as argument.</p>
<div>
<pre>package com.design.strategy;
public interface PaymentStrategy {
	public void pay(int amount);
}</pre>
</div>
<p panel-id="panel-id.0">Now we will have to create concrete implementations of algorithms for payment using credit/debit card or through paypal.</p>
<pre>package com.design.strategy;
public class CreditCardStrategy implements PaymentStrategy {
	private String name;
	private String cardNumber;
	private String cvv;
	private String dateOfExpiry;

	public CreditCardStrategy(String nm, String ccNum, String cvv, String expiryDate){
		this.name=nm;
		this.cardNumber=ccNum;
		this.cvv=cvv;
		this.dateOfExpiry=expiryDate;
	}
	@Override
	public void pay(int amount) {
		System.out.println(amount +" paid with credit/debit card");
	}

}</pre>

<pre>package com.design.strategy;
public class PaypalStrategy implements PaymentStrategy {
	private String emailId;
	private String password;
	public PaypalStrategy(String email, String pwd){
		this.emailId=email;
		this.password=pwd;
	}
	@Override
	public void pay(int amount) {
		System.out.println(amount + " paid using Paypal.");
	}
}</pre>
<p panel-id="panel-id.0">Now our algorithms are ready and we can implement Shopping Cart and payment method will require input as Payment strategy.</p>
<pre>package com.design.strategy;
public class Item {
	private String upcCode;
	private int price;
	public Item(String upc, int cost){
		this.upcCode=upc;
		this.price=cost;
	}
	public String getUpcCode() {
		return upcCode;
	}
	public int getPrice() {
		return price;
	}
}</pre>
<pre>package com.design.strategy;
import java.text.DecimalFormat;
import java.util.ArrayList;
import java.util.List;
public class ShoppingCart {
	//List of items
	List&lt;Item&gt; items;
	public ShoppingCart(){
		this.items=new ArrayList&lt;Item&gt;();
	}
	public void addItem(Item item){
		this.items.add(item);
	}
	public void removeItem(Item item){
		this.items.remove(item);
	}
	public int calculateTotal(){
		int sum = 0;
		for(Item item : items){
			sum += item.getPrice();
		}
		return sum;
	}
	public void pay(PaymentStrategy paymentMethod){
		int amount = calculateTotal();
		paymentMethod.pay(amount);
	}
}</pre>
<p panel-id="panel-id.0">Notice that payment method of shopping cart requires payment algorithm as argument and doesn’t store it anywhere as instance variable.</p>
<p panel-id="panel-id.0">Let’s test our setup with a simple program.</p>
<pre>package com.design.strategy;
public class ShoppingCartTest {
	public static void main(String[] args) {
		ShoppingCart cart = new ShoppingCart();

		Item item1 = new Item("1234",10);
		Item item2 = new Item("5678",40);

		cart.addItem(item1);
		cart.addItem(item2);

		//pay by paypal
		cart.pay(new PaypalStrategy("myemail@example.com", "mypwd"));

		//pay by credit card
		cart.pay(new CreditCardStrategy("Pankaj Kumar", "1234567890123456", "786", "12/15"));
	}
}</pre>
