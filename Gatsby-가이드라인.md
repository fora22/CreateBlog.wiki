# GATSBY: 설치
Gatsby 사이트를 생성하기 위해서는 [Node.js](https://nodejs.org/en/)이라는 자바스크립트 런타임 환경을 필요로 하다. Node.js의 역할은 웹사이트를 생성하는데 필요한 패키지를 불러오기 위해서이며, 해당 패키지를 관리하는 npm 소프트웨어가 함께 설치된다. 파이썬에 비교하면 각각 파이썬 [패키지](https://gko95.github.io/docs/programming/ko/PRGMING_Python/#패키지) 및 [pip](https://gko95.github.io/docs/programming/ko/PRGMING_Python/#pip)와 동격이다.

Gatsby 사이트를 생성 및 실행하기 위해서는 `gatsby-cli` 패키지를 설치해야 한다.

```bash
npm install -g gatsby-cli
```

여기서 `-g`는 시스템 전체에서 패키지를 사용할 수 있다는 것을 의미한다. 해당 옵션을 명시하지 않았을 경우, 명령어를 입력한 경로에 `gatsby-cli` 패키지가 설치된다. 즉, `gatsby-cli`를 사용하기 위해 매번 패키지가 위치한 경로로 이동해야 하는 불편함이 발생한다.

Gatsby 사이트를 생성하고 싶은 위치로 이동한 다음, 아래의 명령어를 입력한다.

```bash
npm init gatsby
```

이는 [React](https://reactjs.org/) 자바스크립트 라이브러리를 사용한 매우 간단한 페이지 및 Gatsby 설정 파일, 그리고 패키지 관리 JSON 파일을 생성한다.

생성된 웹사이트를 로컬에서 확인하려면 다음 명령어를 입력하여 `http://localhost:8000/`로 이동한다.

```bash
npm run develop
```

실행되고 있는 웹사이트를 종료하려면 터미널에서 `Ctrl+C` 단축키를 누른다.

# GATSBY: 설정
Gatsby 사이트는 Node.js 패키지에 크게 의존한다. 패키지들은 Gatsby 플러그인을 구성하며, 적용하고자 하는 플러그인들은 `gatsby-config.js` 파일의 `plugins` 설정 옵션에 입력된다. 다음은 `gatsby-config.js`에 들어있는 코드를 간략하게 보여준다.

```javascript
module.exports = {
  siteMetadata: {
    title: "Welcome to Gatsby Website!",
  },
  plugins: [
    "gatsby-plugin-sass",
    "gatsby-transformer-remark",
    {
      resolve: "gatsby-source-filesystem",
      options: {
        name: "pages",
        path: "./src/pages/",
      },
      __key: "pages",
    },
  ],
}
```

가장 첫 번째 줄에 있는 `module` 객체는 본래 자바스크립트 구문이 아니다: 모듈 생태계 관례를 정의하기 위한 [CommonJS](https://nodejs.org/docs/latest/api/modules.html) 규격을 따르며, `module`은 현재 자바스크립트 파일인 `gatsby-config.js` 스스로를 가리킨다.

`module.exports`는 자바스크립트의 `export` 문과 동일한 역할을 한다; `module.exports`로 내보낼 데이터를 지정할 시, `require()` 함수에 모듈 혹은 경로를 전달인자로 건네주므로써 해당 모듈의 데이터 및 함수를 호출할 수 있다. 다음은 CommonJS로 `gatsby-config.js` 모듈의 데이터를 불러오는 예시 코드이다.

```javascript
let variable = require("../../gatsby-config.js");

variable.siteMetadata.title;
```
```
Welcome to Gatsby Website!
```

`plugins` 옵션에 입력된 플러그인들도 마찬가지로 npm으로 설치된 `gatsby-cli`에서 동일한 방법으로 읽어낸다. 어떠한 플러그인이 호출해야 하는지 확인한 Gatsby는 `node_modules` 로컬 폴더에서 해당 플러그인 패키지를 불러와 웹사이트를 구성한다. 그러므로 Gatsby의 `gatsby-config.js`를 유사한 웹사이트 생성 프레임워크인 Jekyll과 비교하면 `_config.yml`과 동일하다.

다음은 Gatsby 설정 모듈에서 가지는 일부 옵션들과 그에 대한 설명이다.

* `siteMetadata`: 웹사이트의 모든 페이지에 동일하게 제공할 데이터를 저장한다. 대표적인 예로 웹사이트 제목이나, 사용자 이름 등을 해당 옵션에 입력한다.
* `plugins`: Gatsby 웹사이트에 적용할 플러그인들을 입력받는다. 만일 옵션 설정이 필요한 플러그인일 경우, 객체를 만들어 `resolve` 속성에는 플러그인 이름과 `options` 속성에 옵션 설정을 입력한다. 위의 예시 코드에서는 `gatsby-source-filesystem`이 이에 대한 예시를 보여주고 있다.
* `flags`: Gatsby 웹사이트에 플래그를 설정한다. 플래그 종류에 설명은 [여기](https://github.com/gatsbyjs/gatsby/blob/master/packages/gatsby/src/utils/flags.ts)에서 확인할 수 있다.

## 패키지 관리
Gatsby 사이트는 설치된 플러그인에 크게 의존한다. 그리고 플러그인들을 적용하기 위해서는 Node.js 패키지로 우선 설치되어야 한다. `package.json` 파일의 `dependencies`를 확인하면 현재 로컬 `node_modules` 폴더에 어떠한 패키지가 설치되어 있는지 볼 수 있다. Gatsby 웹사이트에 적용하고 싶은 플러그인을 패키지를 설치하려면 JSON 파일에 해당 패키지 이름 (그리고 버전)을 입력하고 다음 명령어를 입력한다.

```bash
npm install
```

반대로 제거하기 위해서는 플러그인 패키지 이름 (그리고 버전)을 삭제한 다음 동일한 명령어를 입력한다. 그러면 `node_modules` 폴더에 플러그인 패키지 및 이에 필요한 의존성 패키지들이 함께 설치된다.

여기서 Git을 예의주시한 사용자는 `package-lock.json` 파일에도 변화가 발생한 것을 확인하였을 것이다. 해당 JSON 파일은 패키지 버전을 제어하는데 사용되며, 각 버전에 사용된 기호들은 다음을 의미한다.

* `0.13.0`: 반드시 버전 `0.13.0`만을 사용한다.
* `^0.13.0`: 버전 `0.13.0` 이상을 사용한다.
* `~0.13.0`: 버전 `0.13.0` 이상, `0.14.0` 미만을 사용한다.

이는 패키지 간의 호환성에 있어서 매우 중요한 제어요소이다. Gatsby의 `package.json` 및 `package-lock.json` 파일을 유사한 Jekyll과 비교하면 각각 `Gemfile` 및 `Gemfile.lock`와 동일하다.

