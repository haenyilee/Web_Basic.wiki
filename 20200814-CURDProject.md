# 프로젝트 생성
# 자바 리소스 라이브러리 변경
- Java Resources > Libraries > JRE System Library > Properties > Workspace default JRE(jdk 1.8.0_251)

# 패키기 생성
com.sist.dao

# 클래스 생성
BoardDAO
BoardVO



# BoardVO
```java
package com.sist.dao;

import java.util.Date;

public class BoardVO {
	private int no;
	private String name;
	private String subject;
	private String content;
	private String pwd;
	private Date regdate;
	private int hit;
}
```
- 캡슐화
```java
package com.sist.dao;

import java.util.Date;

public class BoardVO {
	private int no;
	private String name;
	private String subject;
	private String content;
	private String pwd;
	private Date regdate;
	private int hit;
	public int getNo() {
		return no;
	}
	public void setNo(int no) {
		this.no = no;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getSubject() {
		return subject;
	}
	public void setSubject(String subject) {
		this.subject = subject;
	}
	public String getContent() {
		return content;
	}
	public void setContent(String content) {
		this.content = content;
	}
	public String getPwd() {
		return pwd;
	}
	public void setPwd(String pwd) {
		this.pwd = pwd;
	}
	public Date getRegdate() {
		return regdate;
	}
	public void setRegdate(Date regdate) {
		this.regdate = regdate;
	}
	public int getHit() {
		return hit;
	}
	public void setHit(int hit) {
		this.hit = hit;
	}
	
}
```
# BoardDAO

## 오라클 연결
```java
package com.sist.dao;
import java.util.*;
import java.sql.*;

public class BoardDAO {
	// 연결 , SQL문장 전송 객체 생성

	// 오라클 주소 작성
			
	// 연결 준비
	// 드라이버 등록


}
```
## 오라클 연결 & 해제 메소드
```JAVA
public class BoardDAO {
	// 연결 , SQL문장 전송 객체 생성

	// 오라클 주소 작성
			
	// 연결 준비
	// 드라이버 등록

	// 연결&연결 끊기 메소드 생성

}
```

## 구현하고자 하는 기능 만들기
```JAVA
public class BoardDAO {
	// 연결 , SQL문장 전송 객체 생성

	// 오라클 주소 작성
			
	// 연결 준비
	// 드라이버 등록

	// 연결&연결 끊기 메소드 생성

	// 기능
	// 1. 목록(게시판) => SELECT
	// 2. 내용보기  => SELECT (WHERE)
	// 3. 글쓰기  => INSERT
	// 4. 글수정  => UPDATE
	// 5. 글삭제  => DELETE
	// 6. 찾기  => SELECT (LIKE)

}
```
#### 목록 출력 기능
```JAVA
	// 기능
	// 1. 목록(게시판) => SELECT

			// 연결

			// SQL문장 전송			
			/* 주의 : 최신 등록된 게시물 먼저 출력하기 */

			// SQL 실행 후에 결과값 받기

			// 결과값을 Arraylist에 넣기
					// 한줄씩 저장하기 : VO 11개 읽어와야함(총 RECORD 11개니까)


	// 2. 내용보기  => SELECT (WHERE)
	// 3. 글쓰기  => INSERT
	// 4. 글수정  => UPDATE
	// 5. 글삭제  => DELETE
	// 6. 찾기  => SELECT (LIKE)

}
```
resultset 은 원래 recordset이었음
근데 ms에서 먼저써서 클래스 이름 바뀜
이건 sql record 한줄씩 읽어오는 클래스임
- rs.next() : 출력한 첫번쨰줄부터 마지막줄까지 읽어온다



# 패키기 생성
com.sist.board

# 서블릿 생성
- BoardList : 목록 출력하는 서블릿

- 브라우저랑 자바 연결하는 웹서버가 바로 톰캣임
- 웹서버, 오라클은 서버가 이미 만들어져 있기 때문에 둘을 연결만 시켜주면됨
- 그 연결을 자바 DAO(Database Access Object)가 함
- 웹서버와 컴퓨터 화면을 연결하는 것은 html임
  - ```out.println();```은 결과를 브라우저로 보내겠다는 뜻임
  - ```System.out.println();```은 내 시스템 도스창으로 결과를 보내겠다라는 뜻임

![](https://image2.slideserve.com/5105022/slide8-l.jpg)


# BoardList(Servlet)
#### 게시판 목록을 웹에서 출력하기
- 게시판 목록의 컬럼까지 출력하기

```java
package com.sist.board;

import java.io.*;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;


@WebServlet("/BoardList")
public class BoardList extends HttpServlet {
	private static final long serialVersionUID = 1L;


	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		// 브라우저 실행 화면 => HTML
		// 브라우저에 HTML문서를 전송할 것이라고 알리기
		// HTML을 브라우저로 전송 시작
		PrintWriter out=response.getWriter();
		out.println("<html>");
		out.println("<head>");
		
		// css 모양 가져오기
		out.println("<link rel=>");
		out.println("<style type=text/css>");
		out.println(".row {margin:0px auto;width:700px}"); 
		out.println("h2 {text-align:center}"); // 가운데 출력
		out.println("</style>");
		out.println("</head>");
		out.println("<body>");
		out.println("<div class=container>");		
		out.println("<div class=row>");
		// 디자인된 클래스 가져오기?
		out.println("<table class=\"table table-hover\">");
		out.println("<tr class=danger>"); // danger : 빨간색 (긁어오는 호버규칙?)
		out.println("<th class=text-center width==10%>번호</th>");
		out.println("<th class=text-center width==10%>제목</th>");
		out.println("<th class=text-center width==10%>이름</th>");
		out.println("<th class=text-center width==10%>작성일</th>");
		out.println("<th class=text-center width==10%>조회수</th>");
		out.println("</tr>");

		// 출력
		
		out.println("</table>");
		out.println("</div>");
		out.println("</div>");
		out.println("</body>");
		out.println("</html>");
		
		// 
 	}

}
```
- 튜플, row 데이터 출력하기

# BoardInsert
- 글작성하는 페이지 만들기
- 글 다 작성해서 완료 버튼 누르면  글목록 데이터에 추가되어야함
- 화면은 글목록 페이지로 되돌아가야함

# BoardDAO
- 글쓰기 메소드 만들기

//executequery와 차이점 : executeUpdate()은 autocommit!(insert,update,delete)
			ps.executeUpdate();


# BoardInsert
		// DAO로 VO에 묶은 값들을 전달하면 => INSERT하라고 SQL문장 전송해서 => 데이터에 쌓으면됨
		BoardDAO dao=new BoardDAO();
		dao.boardInsert(vo);


# BoardDAO
- 글 상세보기 메서드 만들기