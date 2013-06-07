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