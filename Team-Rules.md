## Team Rules 📝

:hash: 내 코드 외에 상의 없이 코드를 수정하지 않습니다.

:hash: 변경사항이 생길 시 즉시 팀원들에게 공유해야합니다.

:hash: __git 활용 개발 프로세스__
--
+ __Branch Rule__
  ```sh
  feature/work_unit/feature_name
  ```
+ __Commit Message Rule__
   ```sh
   feature/work_unit : commit message
   //전역 단위 process 수정 시
   feature/project : commit message
   ```
   __Commit시 사용하는 동사__
   + 기능 추가 : Add
   + 기능 수정 : Modified
   + 버그 수정 : Fix 
   + 파일 삭제 및 기능 삭제 : Delete
+ __(Optional) Conflict during PR__
  
   +  merge하려는 대상 branch와 충돌이 나면 대상 branch를 rebase해서 적절히 충돌을 해결하고 force push 
      `git push origin -f`합니다.
+  절대 임의로 `Squash and merge`를 하지 않습니다.
+  릴리즈가 결정되면 `dev` branch를 `master` branch에 merge하는 PR을 작성하고 리뷰 후 merge를 합니다
   (`master` ← `dev`)

:hash: __Code Style__
--
* __변수 이름 - CamelCase__

* __파일, 생성자 이름 - PascalCase__

* __디자인 패턴 - MVC__

| ESLint 🔧 & Prettier 🎨 | common settings|
| :-| :-----------|
| **code_rules** | AirBnb-style-guide (EsLint) |
| **parser** | babel-eslint (EsLint) |
| **semi**    | true (Prettier) |
| **singleQuote**    |  true (Prettier) |
| **react/prop-types (EsLint & client)** | 1  |
--- 
| Client (React) 🎨 | |
| :-| :-----------|
| **React Design pattern** | Presentational and Container Components  |
| **Redux Design pattern** | Ducks pattern |

:hash: __Node & NPM Version__

<img src="https://img.shields.io/badge/node-v12.18.3-green?logo=node.js&logoColor=green&style=for-the-badge"/>
<img src="https://img.shields.io/badge/npm-v6.14.6-red?logo=npm&style=for-the-badge""/>
