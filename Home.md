# 📃 메인 페이지
## 📌 인기 많은 SNS 보기, 여러 사람들이 만든 창작물 보기
### 슬라이드
- 슬라이드 이동은 페이지 로딩이 없는 ajax 로 처리, 슬라이드 하나 당 나오는 sns 개수는 jsp 에서 forEach 로 반복문을 돌림
- 슬라이드에서 sns 팔로우 시 색깔 변환 ajax 로 처리, 로그인 할 경우에만 팔로우가 가능하고 로그인 시 본인이 팔로우 했으면 색깔 유지
- Json 으로 데이터를 보내주기 위해 Gson 사용

## 💻 코드
### 메인 FrontContrller


### 슬라이드
<details>
<summary> MainFollowOKController.java </summary>
````java
//슬라이드 - MainFollowOKController 
package com.pandang.app.main;

import java.io.IOException;
import java.io.PrintWriter;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.google.gson.Gson;
import com.google.gson.JsonElement;
import com.google.gson.JsonParser;
import com.pandang.app.Execute;
import com.pandang.app.main.dao.MainDAO;
import com.pandang.app.main.dto.MainDTO;
import com.pandang.app.main.vo.MainFollowVO;
import com.pandang.app.main.vo.MainFollowingVO;
import com.pandang.app.main.vo.MainLikeViewVO;
import com.pandang.app.main.vo.MainVO;
import com.pandang.app.sns.dao.SnsDAO;

public class MainFollowOKController implements Execute{

	@Override
	public void execute(HttpServletRequest req, HttpServletResponse resp) throws ServletException, IOException {
		MainDAO mainDAO = new MainDAO();
		Gson gson = new Gson();
		int memberNumberTo = Integer.valueOf(req.getParameter("followNumber"));
		int memberNumberFrom = (Integer)req.getSession().getAttribute("memberNumber");
		MainFollowingVO mainFollowingVO = new MainFollowingVO();
		
		mainFollowingVO.setMemberNumberTo(memberNumberTo);
		mainFollowingVO.setMemberNumberFrom(memberNumberFrom);
		
		
		int result = mainDAO.selectFollowing(mainFollowingVO);
		String outResult = null; 
		if(result == 0) {
			mainDAO.insertFollow(mainFollowingVO);
			outResult = "insert";
		}else {
			mainDAO.deleteFollow(mainFollowingVO);
			outResult = "delete";
		}
		
		resp.setContentType("text/html; utf-8");
		PrintWriter out = resp.getWriter();
		
		out.print(outResult);
		out.close();
	}
}

````
</details>
