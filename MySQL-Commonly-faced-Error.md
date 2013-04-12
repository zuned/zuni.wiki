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