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


<p>How to write thread-safe singleton class </p>
<pre>
	public synchronized static Singleton getInstance() {
	   if(singleton == null) {
		  simulateRandomActivity();
		  singleton = new Singleton();
	   }
	   logger.info("created singleton: " + singleton);
	   return singleton;
	}
</pre>
<p>Because synchronization is very expensive performance-wise (synchronized methods can run up to 100 times slower than unsynchronized methods), perhaps we can introduce a performance enhancement that only synchronizes the singleton assignment in getInstance().</p>
<p><strong>A performance enhancement</strong></p>
<pre>
	public static Singleton getInstance() {
	   if(singleton == null) {
		  synchronized(Singleton.class) { 
			 singleton = new Singleton();
		  }
	   }
	   return singleton;
	}
</pre>
<p>Instead of synchronizing the entire method, the preceding code fragment only synchronizes the critical code. However, the preceding code fragment is not thread-safe. Consider the following scenario: Thread 1 enters the synchronized block, and, before it can assign the singleton member variable, the thread is preempted. Subsequently, another thread can enter the if block. The second thread will wait for the first thread to finish, but we will still wind up with two distinct singleton instances. Is there a way to fix this problem? Read on.</p>
<p><strong>Double-checked locking</strong></p>
<p>Double-checked locking is a technique that, at first glance, appears to make lazy instantiation thread-safe. That technique is illustrated in the following code fragment:</p>
<pre>
	public static Singleton getInstance() {
	  if(singleton == null) {
		 synchronized(Singleton.class) {
		   if(singleton == null) {
			 singleton = new Singleton();
		   }
		}
	  }
	  return singleton;
	}
</pre>
<p>What happens if two threads simultaneously access getInstance()? Imagine Thread 1 enters the synchronized block and is preempted. Subsequently, a second thread enters the if block. When Thread 1 exits the synchronized block, Thread 2 makes a second check to see if the singleton instance is still null. Since Thread 1 set the singleton member variable, Thread 2's second check will fail, and a second singleton will not be created. Or so it seems.</p>
<p>Unfortunately, double-checked locking is not guaranteed to work because the compiler is free to assign a value to the singleton member variable before the singleton's constructor is called. If that happens, Thread 1 can be preempted after the singleton reference has been assigned, but before the singleton is initialized, so Thread 2 can return a reference to an uninitialized singleton instance.</p>
<p>Since double-checked locking is not guaranteed to work, you must synchronize the entire getInstance() method. However, another alternative is simple, fast, and thread-safe.</p>

<p><strong>An alternative thread-safe singleton implementation</strong></p>
<pre>
	public class Singleton {
	   public final static Singleton INSTANCE = new Singleton();
	   private Singleton() {
			 // Exists only to defeat instantiation.
		  }
	}
</pre>
<p>This is also called <strong>Eager instantiation</strong> Means the Object created at time of class loading </p>

<a herf='http://www.javaworld.com/article/2073352/core-java/simply-singleton.html?page=2'>To Further deep study refer click here <a>
