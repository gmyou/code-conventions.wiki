Welcome to the code-convension wiki!

# Language

## PHP

### Method(Function)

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

### Model

* 모델은 `Entity` 개념이니 이름에 `s`를 안붙인다

## View

* 등록과 수정에 차이가 없다면 `edit` 하나로 간다
* 왠만하면 `ajax`를 이용하여 제자리에서 처리한다


# DBMS

## SQL

* join문의 경우 테이블 Alias를 t1, t2 처럼 하지 않는다

> 중간에 추가로 넣기가 민망

* PK는 `{table명}_idx`, FK도 마찬가지 (예, `{연관 table명}_idx`)

> id, idx만 넣으면 Query문도 헷갈리고 Application단 작업시에도 헷갈린다
