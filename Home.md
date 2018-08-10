Welcome to the code-convension wiki!

# PHP

## Method(Function)

* url path에 해당되는 method는 영문 소문자와 `-`나 `_`를 사용한다

   * 좋은예) gmyou.com/member/login, gmyou.com/member-login, gmyou.com/member_login
   * 나쁜예) gmyou.com/memberLogin

* 내부에서 사용하는 method는 path와 구분되며 가독성이 좋은 [Camel 표기법](https://zetawiki.com/wiki/%EC%B9%B4%EB%A9%9C%ED%91%9C%EA%B8%B0%EB%B2%95_camelCase,_%ED%8C%8C%EC%8A%A4%EC%B9%BC%ED%91%9C%EA%B8%B0%EB%B2%95_PascalCase)를 따른다

  * 좋은예) function memberLogin() {}
  * 나쁜예) function member_login() {} (`path`와 겹치지 않게 명명하여 빠른 검색에 의한 디버깅)

* 명명 규칙

  * Prefix : select, insert, update, delete, get, set
  * Postfix : Info, List(s)
  * Option : By, From, With

    * 좋은예) function selectMemberInfoByIdx() {}

* Private Method의 경우 앞에 `_`를 붙인다 