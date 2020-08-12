
# DeptVO

# EmpVO
## 1.컬럼명대로 객체생성 & 캡슐화
```java
package com.sist.join;

import java.util.Date;

public class EmpVO {
	// 컬럼명대로 변수만들기(객체생성?)
	private int empno;
	private String ename;
	private String job;
	private int mgr; // 사번
	private Date hiredate;
	private double sal;
	private double comm;
	private int deptno;
	
	// 캡슐화
	public int getEmpno() {
		return empno;
	}
	public void setEmpno(int empno) {
		this.empno = empno;
	}
	public String getEname() {
		return ename;
	}
	public void setEname(String ename) {
		this.ename = ename;
	}
	public String getJob() {
		return job;
	}
	public void setJob(String job) {
		this.job = job;
	}
	public int getMgr() {
		return mgr;
	}
	public void setMgr(int mgr) {
		this.mgr = mgr;
	}
	public Date getHiredate() {
		return hiredate;
	}
	public void setHiredate(Date hiredate) {
		this.hiredate = hiredate;
	}
	public double getSal() {
		return sal;
	}
	public void setSal(double sal) {
		this.sal = sal;
	}
	public double getComm() {
		return comm;
	}
	public void setComm(double comm) {
		this.comm = comm;
	}
	public int getDeptno() {
		return deptno;
	}
	public void setDeptno(int deptno) {
		this.deptno = deptno;
	}
	
}

```


## 2. DeptVO 클래스 가져오기
```java
package com.sist.join;

import java.util.Date;

public class EmpVO {
	private int empno;
	private String ename;
	private String job;
	private int mgr; // 사번
	private Date hiredate;
	private double sal;
	private double comm;
	private int deptno;
	

	public int getEmpno() {
		return empno;
	}
	public void setEmpno(int empno) {
		this.empno = empno;
	}
	public String getEname() {
		return ename;
	}
	public void setEname(String ename) {
		this.ename = ename;
	}
	public String getJob() {
		return job;
	}
	public void setJob(String job) {
		this.job = job;
	}
	public int getMgr() {
		return mgr;
	}
	public void setMgr(int mgr) {
		this.mgr = mgr;
	}
	public Date getHiredate() {
		return hiredate;
	}
	public void setHiredate(Date hiredate) {
		this.hiredate = hiredate;
	}
	public double getSal() {
		return sal;
	}
	public void setSal(double sal) {
		this.sal = sal;
	}
	public double getComm() {
		return comm;
	}
	public void setComm(double comm) {
		this.comm = comm;
	}
	public int getDeptno() {
		return deptno;
	}
	public void setDeptno(int deptno) {
		this.deptno = deptno;
	}
	
	
	// deptVO가져오기 = 포함클래스 JOIN
	private DeptVO dvo= new DeptVO();
	
	public DeptVO getDvo() {
		return dvo;
	}
	public void setDvo(DeptVO dvo) {
		this.dvo = dvo;
	}
}

```

- ArrayList에 DeptVO의 정보, EmpVO의 정보를 따로따로 가져와서 담을 수 없어서, 하나의 VO에 모든 정보를 담아줘야함
  - ArrayList의 형식 : public ArrayList<EmpVO>이므로, EmpVO와 DeptVO에서 각자 값을 가져와 하나의 ArrayList에 담을 수 없음
- class를 첨부해서 가져와야함

# EmpDAO
## 1. 오라클 연결
```java
package com.sist.join;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;

public class EmpDAO {


	// 연결 객체
	private Connection conn;

	// 쿼리 객체
	private PreparedStatement ps;
	
	// 오라클 주소 객체
	private final String URL="jdbc:oracle:thin:@localhost:1521:XE";
	
	// 드라이버 설치 메소드
	public EmpDAO()
	{
		// 생성자의 역할 (1) 멤버변수의 초기화 (2) 네트워크 서버 연결 -> 시작하자마자 서버 연결위함
		try {
			Class.forName("oracle.jdbc.driver.OracleDriver");
		} catch (Exception e) {
			System.out.println(e.getMessage());
		}
	}
	

	// 오라클 연결 메소드	
	public void getConnection() {
		try {
			// 연결 명령어 : conn hr/happy
			conn=DriverManager.getConnection(URL,"hr","happy");
		} catch (Exception e) {}
	}
	
	// 오라클 연결 종료 메소드
	public void disConnection() {
		try {
			if(ps!=null) ps.close();
			if(conn!=null) conn.close();
		} catch (Exception e) {}
	}
	
	
}

```
## 2. empDeptJoinData()클래스 생성
- EmpVO와 DeptVO의 객체를 담기위해 ArrayList 생성해야함

```java
package com.sist.join;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.util.ArrayList;

public class EmpDAO {

	// 연결 객체
	// 쿼리 객체
	// 오라클 주소 객체
	// 드라이버 설치 메소드

	// 오라클 연결 메소드	
	// 오라클 연결 종료 메소드
	
	// EmpVO와 DeptVO의 객체를 담을 ArrayList 생성
	public ArrayList<EmpVO> empDeptJoinData()
	{
		ArrayList<EmpVO> list=
				new ArrayList<EmpVO>();
		
		return list;
	}
```

# EmpServlet