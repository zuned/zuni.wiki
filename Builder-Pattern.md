<p>Builder pattern is used to construct a complex object step by step and the final step will return the object. The process of constructing an object should be generic so that it can be used to create different representations of the same object.</p>
<p>For example, you can consider construction of a home. Home is the final end product (object) that is to be returned as the output of the construction process. It will have many steps, like basement construction, wall construction and so on roof construction. Finally the whole home object is returned. Here using the same process you can build houses with different properties.</p>
<p><strong>“Separate the construction of a complex object from its representation so that the same construction process can create different representations” [GoF 94]</strong></p>


<h3>What is the difference between abstract factory and builder pattern?</h3>
<p>Abstract Factory Pattern may also be used to construct a complex object, then what is the difference with builder pattern? In builder pattern emphasis is on ‘step by step’. Builder pattern will have many number of small steps. Those every steps will have small units of logic enclosed in it. There will also be a sequence involved. It will start from step 1 and will go on upto step n and the final step is returning the object. In these steps, every step will add some value in construction of the object. That is you can imagine that the object grows stage by stage. Builder will return the object in last step. But in abstract factory how complex the built object might be, it will not have step by step object construction.<br>
</p>

<h3>Sample builder design pattern implementation in Java API</h3>
<p><a href="http://java.sun.com/j2se/1.4.2/docs/api/javax/xml/parsers/DocumentBuilderFactory.html">DocumentBuilderFactory</a> , StringBuffer, StringBuilder are some examples of builder pattern usage in java API.</p>
<h3>Sample Java Source Code for Builder Pattern</h3>
<p>Following is the interface, that will be returned as the product from the builder.</p>
<pre>
package com.sample.designpattern.builder;
public interface HousePlan {
  public void setBasement(String basement);
  public void setStructure(String structure);
  public void setRoof(String roof);
  public void setInterior(String interior);
}
</pre>
<p>The builder constructs an implementation for the following class.</p>
<pre>
package com.sample.designpattern.builder;
public class House implements HousePlan {
  private String basement;
  private String structure;
  private String roof;
  private String interior;
  public void setBasement(String basement) {
    this.basement = basement;
  }
  public void setStructure(String structure) {
    this.structure = structure;
  }
  public void setRoof(String roof) {
    this.roof = roof;
  }
  public void setInterior(String interior) {
    this.interior = interior;
  }
}
</pre>
<p>Builder interface. We will have multiple different implementation of this interface in order to facilitate, the same construction process to create different representations.</p>
<pre>
package com.sample.designpattern.builder;
public interface HouseBuilder {
  public void buildBasement();
  public void buildStructure();
  public void bulidRoof();
  public void buildInterior();
  public House getHouse();
}
</pre>
<p>First implementation of a builder.</p>
<pre>
package com.sample.designpattern.builder;
public class IglooHouseBuilder implements HouseBuilder {
  private House house;
  public IglooHouseBuilder() {
    this.house = new House();
  }
  public void buildBasement() {
    house.setBasement("Ice Bars");
  }
  public void buildStructure() {
    house.setStructure("Ice Blocks");
  }
  public void buildInterior() {
    house.setInterior("Ice Carvings");
  }
  public void bulidRoof() {
    house.setRoof("Ice Dome");
  }
  public House getHouse() {
    return this.house;
  }
}
</pre>
<p>Second implementation of a builder. Tipi is a type of eskimo house.</p>
<pre>
package com.sample.designpattern.builder;
public class TipiHouseBuilder implements HouseBuilder {
  private House house;
  public TipiHouseBuilder() {
    this.house = new House();
  }
  public void buildBasement() {
    house.setBasement("Wooden Poles");
  }
  public void buildStructure() {
    house.setStructure("Wood and Ice");
  }
  public void buildInterior() {
    house.setInterior("Fire Wood");
  }
  public void bulidRoof() {
    house.setRoof("Wood, caribou and seal skins");
  }
  public House getHouse() {
    return this.house;
  }
}
</pre>
<p>Following class constructs the house and most importantly, this maintains the building sequence of object.</p>
<pre>
package com.sample.designpattern.builder;
public class CivilEngineer {
  private HouseBuilder houseBuilder;
  public CivilEngineer(HouseBuilder houseBuilder){
    this.houseBuilder = houseBuilder;
  }
  public House getHouse() {
    return this.houseBuilder.getHouse();
  }
  public void constructHouse() {
    this.houseBuilder.buildBasement();
    this.houseBuilder.buildStructure();
    this.houseBuilder.bulidRoof();
    this.houseBuilder.buildInterior();
  }
}
</pre>
<p>Testing the sample builder design pattern.</p>
<pre>
package com.sample.designpattern.builder;
public class BuilderSample {
  public static void main(String[] args) {
    HouseBuilder iglooBuilder = new IglooHouseBuilder();
    CivilEngineer engineer = new CivilEngineer(iglooBuilder);
 
    engineer.constructHouse();
 
    House house = engineer.getHouse();
 
    System.out.println("Builder constructed: "+house);
  }
}
</pre>
