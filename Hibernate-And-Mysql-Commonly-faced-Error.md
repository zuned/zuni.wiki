1.
org.springframework.dao.InvalidDataAccessResourceUsageException: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'describe, driving_instructor_id, name, status, valid_up_to) values ('Special Off' at line 1; SQL [n/a]; nested exception is org.hibernate.exception.SQLGrammarException: You have an error in your SQL syntax; check the manual that corresponds to your MySQL server version for the right syntax to use near 'describe, driving_instructor_id, name, status, valid_up_to) values ('Special Off' at line 1


**The above error normally thrown when we used some keyword in table or column name.**

***

2.
Caused by: org.hibernate.AnnotationException: Unknown mappedBy in: com.zuni.drivinginstructor.domain.DrivingInstructor.drivingDetail, referenced property unknown: com.zuni.drivinginstructor.domain.DrivingDetail.drivingInstructor
	at org.hibernate.cfg.OneToOneSecondPass.doSecondPass(OneToOneSecondPass.java:151) ~[hibernate-core-4.1.6.Final.jar:4.1.6.Final]
	at org.hibernate.cfg.Configuration.originalSecondPassCompile(Configuration.java:1593) ~[hibernate-core-4.1.6.Final.jar:4.1.6.Final]
	at org.hibernate.cfg.Configuration.secondPassCompile(Configuration.java:1355) ~[hibernate-core-4.1.6.Final.jar:4.1.6.Final]
	at org.hibernate.cfg.Configuration.buildSessionFactory(Configuration.java:1733) ~[hibernate-core-4.1.6.Final.jar:4.1.6.Final]
	at org.hibernate.ejb.EntityManagerFactoryImpl.<init>(EntityManagerFactoryImpl.java:94) ~[hibernate-entitymanager-4.1.6.Final.jar:4.1.6.Final]
	at org.hibernate.ejb.Ejb3Configuration.buildEntityManagerFactory(Ejb3Configuration.java:905) ~[hibernate-entitymanager-4.1.6.Final.jar:4.1.6.Final]
	... 57 common frames omitted

**Please Check weather mapping is correctly defined , If so please check @Entity is defined on the classes**

***
3. If Size of data stored in DB is greated than 1MB than to to insert data in DB we require to do following changes.
[mysql large db ](http://dev.mysql.com/doc/refman/5.1/en/packet-too-large.html)


***

4. org.springframework.orm.hibernate3.HibernateSystemException: **A collection with cascade="all-delete-orphan" was no longer referenced by the owning entity instance**: com.zuni.serviceprovider.domain.ServiceProvider.specialOffers; **nested exception is org.hibernate.HibernateException: A collection with cascade="all-delete-orphan" was no longer referenced by the owning entity instance**: com.zuni.serviceprovider.domain.ServiceProvider.specialOffers


Fix: the relation ship was @ManytoMany relation ship , and specified CascadeType.ALL <br/> 
I have removed the cascade.<br/><br/>

The correct way of defining @ManyToMany relationship :<br/>
<br/>
@Entity<br/>
public class **Track** {<br/>
@Id<br/>
@Column(name = "TRACK_ID")<br/>
private Long id;<br/><br/>
@ManyToMany(mappedBy="compositions")<br/>
private Set<Composer> composers ;<br/><br/>
}<br/>
<br/>
@Entity<br/>
public class **Composer** {<br/>
@Id<br/>
@Column(name = "COMPOSER_ID")<br/>
private Long id;<br/><br/>
@ManyToMany<br/>
@JoinTable(name="COMPOSER_TRACK",
joinColumns = { @JoinColumn(name = "COMPOSER_ID") },
inverseJoinColumns = { @JoinColumn(name = "TRACK_ID") })<br/>
private Set<Track> compositions;<br/><br/>
}<br/>

<br/><br/>
 
***
org.springframework.orm.hibernate3.HibernateSystemException: A collection with cascade="all-delete-orphan" was no longer referenced by the owning entity instance: 

This we are setting collection in entity object by this way:

public void setObjects(Set<Object> objs ) {
 this.objs = objs;
}


**Solution could be **
public void setObjects(Set<Object> objs ) {
 this.objs.clear();
 this.objs.addAll(objs);
}

***
https://hibernate.atlassian.net/browse/HHH-7605


**java.lang.IllegalStateException: An entity copy was already assigned to a different entity.**


After Making the method transnational issue resolved but still need to analyze why it is happening.


The reason for this error is that you have in the object graph that you are trying to persist multiple objects that:

- Have the same persistence identifier (database id)
- Are not equal (which is either due to having different object identifiers if you haven't overridden equals/hashcode, or have different contents if you have overridden these methods)

Since Hibernate then won't know which of these objects that is the correct representation to be persisted, it throws an exception.
***


<br/>
Caused by: java.lang.IllegalStateException: An entity copy was already assigned to a different entity.<br/>
	at org.hibernate.event.internal.EventCache.put(EventCache.java:184)<br/>
	at org.hibernate.event.internal.DefaultMergeEventListener.entityIsPersistent(DefaultMergeEventListener.java:181)<br/>
	at org.hibernate.event.internal.DefaultMergeEventListener.onMerge(DefaultMergeEventListener.java:157)<br/>
	at org.hibernate.internal.SessionImpl.fireMerge(SessionImpl.java:914)<br/>
	at org.hibernate.internal.SessionImpl.merge(SessionImpl.java:896)<br/>
	at org.hibernate.engine.spi.CascadingAction$6.cascade(CascadingAction.java:288)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeToOne(Cascade.java:380)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeAssociation(Cascade.java:323)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeProperty(Cascade.java:208)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeCollectionElements(Cascade.java:409)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeCollection(Cascade.java:350)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeAssociation(Cascade.java:326)<br/>
	at org.hibernate.engine.internal.Cascade.cascadeProperty(Cascade.java:208)<br/>
	at org.hibernate.engine.internal.Cascade.cascade(Cascade.java:165)<br/>
	at org.hibernate.event.internal.DefaultMergeEventListener.cascadeOnMerge(DefaultMergeEventListener.java:439)
	at <br/>org.hibernate.event.internal.DefaultMergeEventListener.entityIsPersistent(DefaultMergeEventListener.java:183)
	at org.hibernate.event.internal.DefaultMergeEventListener.onMerge(DefaultMergeEventListener.java:157)<br/>
	at org.hibernate.event.internal.DefaultMergeEventListener.onMerge(DefaultMergeEventListener.java:76)<br/>
	at org.hibernate.internal.SessionImpl.fireMerge(SessionImpl.java:904)<br/>
	at org.hibernate.internal.SessionImpl.merge(SessionImpl.java:888)<br/>
	at org.hibernate.internal.SessionImpl.merge(SessionImpl.java:892)<br/>
	at org.hibernate.ejb.AbstractEntityManagerImpl.merge(AbstractEntityManagerImpl.java:879)
	at sun.reflect.GeneratedMethodAccessor422.invoke(Unknown Source)<br/>
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)<br/>
	at java.lang.reflect.Method.invoke(Unknown Source)<br/>
	at org.springframework.orm.jpa.ExtendedEntityManagerCreator$ExtendedEntityManagerInvocationHandler.invoke(ExtendedEntityManagerCreator.java:365)<br/>
	at com.sun.proxy.$Proxy64.merge(Unknown Source)
	at sun.reflect.GeneratedMethodAccessor422.invoke(Unknown Source)
	at sun.reflect.DelegatingMethodAccessorImpl.invoke(Unknown Source)
	at java.lang.reflect.Method.invoke(Unknown Source)
	at <br/>org.springframework.orm.jpa.SharedEntityManagerCreator$SharedEntityManagerInvocationHandler.invoke(SharedEntityManagerCreator.java:240)
	at com.sun.proxy.$Proxy64.merge(Unknown Source)
	at<br/> org.springframework.data.jpa.repository.support.SimpleJpaRepository.save(SimpleJpaRepository.java:344)
<br/><br/>


<strong>Issue Was :</strong>

<hr/>
<strong>object references an unsaved transient instance - save the transient instance before flushing</strong>

<pre>
at org.hibernate.engine.spi.CascadingAction$8.noCascade(CascadingAction.java:380)
	at org.hibernate.engine.internal.Cascade.cascade(Cascade.java:176)
	at org.hibernate.event.internal.AbstractSaveEventListener.cascadeBeforeSave(AbstractSaveEventListener.java:423)
	at org.hibernate.event.internal.DefaultPersistEventListener.justCascade(DefaultPersistEventListener.java:190)
	at org.hibernate.event.internal.DefaultPersistEventListener.entityIsPersistent(DefaultPersistEventListener.java:183)
	at org.hibernate.event.internal.DefaultPersistEventListener.onPersist(DefaultPersistEventListener.java:147)
	at org.hibernate.internal.SessionImpl.firePersistOnFlush(SessionImpl.java:870)
	at org.hibernate.internal.SessionImpl.persistOnFlush(SessionImpl.java:863)
	at org.hibernate.engine.spi.CascadingAction$8.cascade(CascadingAction.java:346)
	at org.hibernate.engine.internal.Cascade.cascadeToOne(Cascade.java:380)
	at org.hibernate.engine.internal.Cascade.cascadeAssociation(Cascade.java:323)
	at org.hibernate.engine.internal.Cascade.cascadeProperty(Cascade.java:208)
	at org.hibernate.engine.internal.Cascade.cascade(Cascade.java:165)
</pre>

<p>
<strong>Ans:</strong>
<div>I was trying to fetch the data from database in the session where already one of entity is available is in persistent context but commit was not executed. So preventing to retrieve stale data ,hibernate execute auto flush. </div>

Because the documentation for FlushMode says
<pre>
The Session is sometimes flushed before query execution in order to ensure that queries never return stale state. This is the default flush mode.
</pre>
So, auto doesn't mean what you think it means. The name is, arguably, badly chosen, but it doesn't mean a flush is made after each session operation. It's thus not similar to JDBC's autocommit, which makes a commit after ever JDBC statement.
</p>


<b>detached entity passed to persist:..</b>

[Detached entity passed to peristent](http://stackoverflow.com/questions/2441598/detached-entity-passed-to-persist-error-with-jpa-ejb-code)
<p>
However, persist operation is intended for brand new transient objects and it fails if id is already assigned. In your case you probably want to call saveOrUpdate instead of persist.
</p>