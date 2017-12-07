drop table orders purge ;

주문테이블(주문번호,주문시간,상품번호,수량)
create table orders(
  oid number primary key,
  orderdate date default sysdate, 
  pnum number references products(num) on delete set null,
  qty number
);

------------------------------------------------------------------------------------------------------------

drop sequence emp_seq;
create sequence emp_seq start with 1 increment by 1 nocache ;

drop table EMPLOYEE purge ;

직원테이블(직원번호,이름,아이디,패스워드,등급)
CREATE TABLE EMPLOYEE (
  num number NOT NULL PRIMARY KEY, 
  name VARCHAR2(45), 
  id varchar2(45), 
  password VARCHAR2(45),
  grande varchar2(45) 
);

insert into employee values(emp_seq.nextval, '김규경', 'ss1', '1234', '사장')
insert into employee values(emp_seq.nextval, '매니저', 'ss2', '1234', '지배인')
insert into employee values(emp_seq.nextval, '한승희', 'ss3', '1234', '직원')
insert into employee values(emp_seq.nextval, '이진오', 'ss4', '1234', '직원')

------------------------------------------------------------------------------------------------------------
drop sequence cate_seq;
create sequence cate_seq start with 1 increment by 1 nocache ;

drop table CATEGORY purge ;

카테고리테이블
CREATE TABLE CATEGORY (
  categoryid number not null primary key, 
  category_name varchar2(45)
);

INSERT INTO CATEGORY VALUES(cate_seq.nextval,'김밥류');
INSERT INTO CATEGORY VALUES(cate_seq.nextval,'면류');
INSERT INTO CATEGORY VALUES(cate_seq.nextval,'분식류');
INSERT INTO CATEGORY VALUES(cate_seq.nextval,'덮밥류');
INSERT INTO CATEGORY VALUES(cate_seq.nextval,'찌개류');
INSERT INTO CATEGORY VALUES(cate_seq.nextval,'기타');

------------------------------------------------------------------------------------------------------------
drop sequence pro_seq;
create sequence pro_seq start with 1 increment by 1 nocache ;

drop table products purge ;

상품테이블
CREATE TABLE products (
  num number primary key, 
  categoryid number notnull, 
  productname varchar2(45), 
  price number, 
  foreign key(categoryid) references CATEGORY(categoryid)
);


INSERT INTO PRODUCT VALUES(pro_seq.nextval,1,'김밥',3000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,1,'치즈김밥',3500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,1,'참치김밥',3500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,1,'계란말이김밥',3500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,1,'소고기김밥',4000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,1,'고추김밥',3500);


INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'라면',2500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'떡라면',3000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'김치라면',3000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'비빔국수',3500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'잔치국수',3500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'우동',4000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'칼국수',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'수제비',4500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,2,'쫄면',4500);

INSERT INTO PRODUCT VALUES(pro_seq.nextval,3,'떡볶이',3000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,3,'라볶이',3500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,3,'떡국',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,3,'만둣국',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,3,'김치만두',3000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,3,'고기만두',3500);


INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'제육덮밥',5500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'오징어덮밥',6000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'참치김치덮밥',5500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'새우볶음밥',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'해물볶음밥',6000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'카레라이스',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,4,'오므라이스',5500);

INSERT INTO PRODUCT VALUES(pro_seq.nextval,5,'된장찌개',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,5,'김치찌개',5000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,5,'부대찌개',6000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,5,'육개장',5500);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,5,'갈비탕',7000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,5,'뚝배기불고기',6000);

INSERT INTO PRODUCT VALUES(pro_seq.nextval,6,'공기밥',1000);
INSERT INTO PRODUCT VALUES(pro_seq.nextval,6,'주먹밥',3000);