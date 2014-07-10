<p><strong>Factory Pattern</strong> is one of most used design pattern in Java. This type of design pattern comes under <strong>Creational Pattern</strong> as this pattern provides one of the best ways to create an object.</p>
<p><em>In Factory pattern, we create object without exposing the creation logic to the client and refer to newly created object using a common interface.</em></p>
<h4>Implementation</h4>
<p>We're going to create a Shape interface and concrete classes implementing the Shape interface. A factory class ShapeFactory is defined as a next step.</p>
<p>FactoryPatternDemo, our demo class will use ShapeFactory to get a Shape object. It will pass information (CIRCLE / RECTANGLE / SQUARE) to ShapeFactory to get the type of object it needs.</p>
<p>Step 1: Create an interface. <em>Shape.java</em> </p>
<pre>
public interface Shape {
   void draw();
}
</pre>
<p>Step 2: Create concrete classes implementing the same interface. <em>Rectangle.java</em> </p>
<pre>
	public class Rectangle implements Shape {
	   @Override
	   public void draw() {
		  System.out.println("Inside Rectangle::draw() method.");
	   }
	}
</pre>
<em>Square.java</em>
<pre>
	public class Square implements Shape {
	   @Override
	   public void draw() {
		  System.out.println("Inside Square::draw() method.");
	   }
	}
</pre>
<em>Circle.java</em>
<pre>
	public class Circle implements Shape {
	   @Override
	   public void draw() {
		  System.out.println("Inside Circle::draw() method.");
	   }
	}
</pre>
<p>Step 3: Create a Factory to generate object of concrete class based on given information. <em>ShapeFactory.java</em> </p>
<pre>
	public class ShapeFactory {
	   //use getShape method to get object of type shape 
	   public Shape getShape(String shapeType){
		  if(shapeType == null){
			 return null;
		  }		
		  if(shapeType.equalsIgnoreCase("CIRCLE")){
			 return new Circle();
		  } else if(shapeType.equalsIgnoreCase("RECTANGLE")){
			 return new Rectangle();
		  } else if(shapeType.equalsIgnoreCase("SQUARE")){
			 return new Square();
		  }
		  return null;
	   }
	}
</pre>
<p>Step 4: Use the Factory to get object of concrete class by passing an information such as type. <em>FactoryPatternDemo.java</em></p>
<pre>
	public class FactoryPatternDemo {
	   public static void main(String[] args) {
		  ShapeFactory shapeFactory = new ShapeFactory();

		  //get an object of Circle and call its draw method.
		  Shape shape1 = shapeFactory.getShape("CIRCLE");

		  //call draw method of Circle
		  shape1.draw();

		  //get an object of Rectangle and call its draw method.
		  Shape shape2 = shapeFactory.getShape("RECTANGLE");

		  //call draw method of Rectangle
		  shape2.draw();

		  //get an object of Square and call its draw method.
		  Shape shape3 = shapeFactory.getShape("SQUARE");

		  //call draw method of circle
		  shape3.draw();
	   }
	}
</pre>
<p>Step 5: Verify the output.</p>
<pre>
	Inside Circle::draw() method.
	Inside Rectangle::draw() method.
	Inside Square::draw() method.
</pre>
