**Conditional unique constraint require on one column**

create unique index i_t1 on BR_CLIENT_MAPPING (case when IS_DELETED = 0 then CLIENT_ID end);

or 
**Conditional unique constraint require on one column**
ALTER TABLE BR_CLIENT_MAPPING ADD (ACTIVE NUMBER(1) GENERATED ALWAYS AS (CASE WHEN IS_DELETED =0 THEN IS_DELETED END));
ALTER TABLE BR_CLIENT_MAPPING ADD CONSTRAINT UNIQUE_BR_CL_ID UNIQUE  (ACTIVE , BROKER_ID,CLIENT_ID);
