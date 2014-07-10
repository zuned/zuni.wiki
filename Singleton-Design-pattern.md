<p>The Singleton design pattern addresses all following concerns:
</p>
<ul>
	<li>Ensure that only one instance of a class is created</li>
	<li>Provide a global point of access to the object</li>
	<li>Allow multiple instances in the future without affecting a singleton class's clients</li>
</ul>
<p><strong>Gang of Four</strong> book describe the Singleton pattern like this:</p>
<blockquote>Ensure a class has only one instance, and provide a global point of access to it.</blockquote>
<pre>
public class ClassicSingleton {
   private static ClassicSingleton instance = null;
   protected ClassicSingleton() {
      // Exists only to defeat instantiation.
   }
   public static ClassicSingleton getInstance() {
      if(instance == null) {
         instance = new ClassicSingleton();
      }
      return instance;
   }
}
</pre>
<p><strong>1. </strong> <strong>Lazy instantiation</strong> it ensures that singleton instances are created only when needed. Example the singleton instance is not created until the getInstance() method is called for the first time</p>

<p><strong>2. </strong> Kindly Note protected constructors can be called by subclasses and by other classes in the same package</p>
<p>This dilemma has two solutions: </p>
<ol>
	<li>You can make the ClassicSingleton constructor private so that only ClassicSingleton() methods call it; however, that means ClassicSingleton cannot be subclassed. Sometimes, that is a desirable solution; if so, it's a good idea to declare your singleton class final, which makes that intention explicit and allows the compiler to apply performance optimizations</li>
	<li>your singleton class in an explicit package, so classes in other packages (including the default package) cannot instantiate singleton instances</li>
</ol>
<p><strong>3. </strong> It's possible to have multiple singleton instances if classes loaded by different classloaders access a singleton. That scenario is not so far-fetched; for example, some servlet containers use distinct classloaders for each servlet, so if two servlets access a singleton, they will each have their own instance</p>
<p><strong>4. </strong> If ClassicSingleton implements the java.io.Serializable interface, the class's instances can be serialized and deserialized. However, if you serialize a singleton object and subsequently deserialize that object more than once, you will have multiple singleton instances.</p>
<p><strong>5. </strong>ClassicSingleton class is not thread-safe. If two threads—we'll call them Thread 1 and Thread 2—call ClassicSingleton.getInstance() at the same time, two ClassicSingleton instances can be created if Thread 1 is preempted just after it enters the if block and control is subsequently given to Thread 2.</p>

