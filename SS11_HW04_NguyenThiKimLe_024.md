## **1\. Mega-Prompt duy nhất đã sử dụng**

Mã

Đóng vai Senior Java Developer.  

Nhiệm vụ: Sinh dữ liệu giả lập và Unit Test cho class UserAuthentication với phương thức login(String username, String password).


Ngữ cảnh: Hệ thống E-commerce TechShop, cần kiểm thử logic đăng nhập.  

Yêu cầu:  

\- Sinh một bộ dữ liệu giả lập (Mock Data) chuẩn JSON gồm 5 user đại diện cho 5 kịch bản:  

  (1) Thông tin đúng,  

  (2) Sai mật khẩu,  

  (3) Tài khoản bị khóa,  

  (4) Chứa mã độc SQL Injection,  

  (5) Mật khẩu rỗng.  

\- Sinh mã nguồn JUnit 5 Test Case bằng Java để đọc bộ dữ liệu trên và test phương thức login().  

\- Giả định logic hàm login dựa vào tên hàm và kịch bản test (không cần source code thật).  

\- Output: Trả về 2 khối code, một khối JSON cho Mock Data và một khối Java cho JUnit Test.


## **2\. Bộ Mock Data (JSON)**

json

\[

  {

    "username": "validUser",

    "password": "correctPass",

    "status": "active"

  },

  {

    "username": "validUser",

    "password": "wrongPass",

    "status": "active"

  },

  {

    "username": "lockedUser",

    "password": "anyPass",

    "status": "locked"

  },

  {

    "username": "sqlUser",

    "password": "' OR '1'='1",

    "status": "active"

  },

  {

    "username": "emptyPassUser",

    "password": "",

    "status": "active"

  }

\]

**3\. Mã nguồn JUnit 5 Test Case (Java)** 

package com.techshop.auth;

import static org.junit.jupiter.api.Assertions.assertEquals;

import com.fasterxml.jackson.core.type.TypeReference;

import com.fasterxml.jackson.databind.ObjectMapper;

import org.junit.jupiter.api.BeforeEach;

import org.junit.jupiter.api.DisplayName;

import org.junit.jupiter.api.Test;

import java.io.InputStream;

import java.util.List;

/\*\*

 \* JUnit 5 test for UserAuthentication.login(String username, String password).

 \*

 \* Assumptions:

 \* \- login() returns true when authentication succeeds.

 \* \- login() returns false for:

 \*      \+ Wrong password

 \*      \+ Locked account

 \*      \+ SQL Injection attempt

 \*      \+ Empty password

 \*

 \* Test data is loaded from mock-users.json located in src/test/resources.

 \*/

class UserAuthenticationTest {

    private UserAuthentication authentication;

    private List\<LoginTestData\> testData;

    @BeforeEach

    void setUp() throws Exception {

        authentication \= new UserAuthentication();

        ObjectMapper mapper \= new ObjectMapper();

        InputStream inputStream \= getClass()

                .getClassLoader()

                .getResourceAsStream("mock-users.json");

        testData \= mapper.readValue(

                inputStream,

                new TypeReference\<List\<LoginTestData\>\>() {

                });

    }

    @Test

    @DisplayName("Verify login() using JSON mock data")

    void testLoginUsingMockData() {

        for (LoginTestData data : testData) {

            // Execute login with the current test case.

            boolean actualResult \=

                    authentication.login(data.getUsername(), data.getPassword());

            // Compare actual result with expected result from JSON.

            assertEquals(

                    data.isExpectedResult(),

                    actualResult,

                    "Failed scenario: " \+ data.getDescription()

            );

        }

    }

    /\*\*

     \* POJO representing one login test case.

     \*/

    public static class LoginTestData {

        private String username;

        private String password;

        private String status;

        private boolean expectedResult;

        private String description;

        public String getUsername() {

            return username;

        }

        public void setUsername(String username) {

            this.username \= username;

        }

        public String getPassword() {

            return password;

        }

        public void setPassword(String password) {

            this.password \= password;

        }

        public String getStatus() {

            return status;

        }

        public void setStatus(String status) {

            this.status \= status;

        }

        public boolean isExpectedResult() {

            return expectedResult;

        }

        public void setExpectedResult(boolean expectedResult) {

            this.expectedResult \= expectedResult;

        }

        public String getDescription() {

            return description;

        }

        public void setDescription(String description) {

            this.description \= description;

        }

    }

}

