# 우리 팀의 프론트&백 코드 컨벤션

협업을 할 때 ~~신경 쓸 게 굉장히 많지만~~ 신경써야 할 부분 중 하나로는 코드 컨벤션이 있습니다.

협의된 코드 컨벤션을 가지고 있는 것은 다양한 장점을 가지고 있습니다.

- 여럿이서 작업하더라도, 코드가 통일성을 가지게 된다 → 불필요한 깃 커밋 delta들이 사라진다
- 코드가 정리된 상태로 유지되기 때문에 가독성이 좋아진다 → 다른 팀원들의 이해를 돕고, 유지보수가 수월해진다

도란도란은 백엔드 언어로는 자바, 프론트 기술스택으로는 Vue를 쓰기로 해서 회의를 통해 각각의 코드 컨벤션을 정했습니다.


## 백

백엔드 코드를 작성할 때는 `Google Java Coding Style` 를 기준으로 기본적인 코드 포맷팅을 하기로 했습니다.

### 설정 방법(intellij 기준)

인텔리제이용 자바 구글 스타일 가이드 xml 파일을 다운 받는다

IntelliJ IDEA > Preferences > Editor > Code Style

Scheme 에서 설정을 눌러 Import Scheme > IntelliJ IDEA code style XML

다운받아놓은 xml 파일을 선택하고 Apply 와 OK를 누른다.

![image](https://user-images.githubusercontent.com/35886730/88159167-e7af6f80-cc47-11ea-9c31-b64a30df8ee3.png)

추가로 깃헙에서 코드리뷰를 할 때 조금 더 높은 가독성을 위해 indent는 스페이스로 대체하였고, tab size와 indent는 각각 4와 4로 설정해주었습니다.

![image](https://user-images.githubusercontent.com/35886730/88159254-031a7a80-cc48-11ea-93dd-e7d4e165291f.png)

(맥 기준) option + command + l 을 누르면 코드가 예쁘게 리포맷되는 것을 볼 수 있네요!

## 프론트

저희 팀은 뷰 프로젝트를 생성할 때 Vue CLI를 사용했습니다. vue CLI로 뷰 프로젝트를 생성하면 이렇게 linter와 formatter 설정을 하는 선택지가 나오는데요.

![image](https://user-images.githubusercontent.com/35886730/88160908-4675e880-cc4a-11ea-905a-f81a6ff24ba1.png)

저희 팀은 디폴트 설정인 `ESLint with error prevention only`를 선택했습니다. 에러를 방지하기 위해 코드 문법을 잡아주는 문법 검사기 같은 역할입니다.

다음은 코드 스타일을 정리해주는 prettier를 설정할 것입니다.

필요한 dependency를 추가해주기 위해  `npm install prettier --save-dev` 를 터미널 창에서 치면 package.json 파일의 devDependencies 목록에 prettier가 추가됩니다.

다음으로 할 일은 .prettierrc.js 파일을 만들어서 설정을 완료해줍니다. 저희 팀의 prettier 설정은 다음과 같습니다.

```java
module.exports = {
  tabWidth: 2,
  useTabs: false,
  semi: true,
  singleQuote: false,
  jsxSingleQuote: false, // JSX에서 singleQuote or doubleQuote
  endOfLine: "lf",
  trailingComma: "all", // comma 항상 붙이기
  bracketSpacing: true, // 객체리터럴에서 { } 사이에 공백을 넣을 것인지
  jsxBracketSameLine: false, // 여러줄의 JSX 요소가 있을때, > 를 마지막 줄의 끝부분에서 닫을 것인지
  arrowParens: "always", // (x) => x : always | x => x : avoid
  printWidth: 80,
};
```

prettier의 설정으로 저장할 때마다 자동으로 reformat 시켜주길 원한다면 prettier 플러그인을 깔아야 합니다.

![image](https://user-images.githubusercontent.com/35886730/88159387-3230ec00-cc48-11ea-9651-bc9f97ab3756.png)

Languages & Frameworks > JavaScript > Libraries 에서 prettier libraries 설치하고,

![image](https://user-images.githubusercontent.com/35886730/88161030-6e654c00-cc4a-11ea-8e9b-5180aa88ce1c.png)

Languages & Frameworks > JavaScript > Prettier 의 Prettier package 경로를 global Prettier로 설정하면 끝입니다.

![image](https://user-images.githubusercontent.com/35886730/88161167-9b196380-cc4a-11ea-9c11-9b212f1a9259.png)

prettier를 저장해주고 싶은 파일에 들어가 command+option+shift+p 를 누르면 코드가 prettier 설정한 대로 예쁘게 리포맷됩니다!

### 참고 사이트

[[ECMAScript] Eslint & Prettier(저장시 자동 reformat) Setting(IntelliJ) | MINJUNG](https://minjung-jeon.github.io/eslint-prettier-intellij/)