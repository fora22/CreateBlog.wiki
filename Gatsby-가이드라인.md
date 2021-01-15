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

## 패지키 관리
Gatsby 사이트는 Node.js 패키지에 크게 의존한다. 생성한 Gatsby 사이트에 적용될 패키지는 `package.json` 파일의 `dependencies`에 입력된다. 실제로 `node_modules` 폴더에 설치된 패키지 목록을 보려면 아래의 명령어로 확인할 수 있다.

```bash
npm list
```

그러면 JSON 파일에 명시된 패키지들을 위주로 설치된 모든 패키지들을 찾아볼 수 있다. 그러나 패키지를 새로 입력하거나 삭제하는 것만으로는 설치된 Node.js 패키지에 아무런 영향을 주지 않는다. 패키지 설치 및 삭제를 반영하기 위해서는 다음 명령어를 입력한다.

```bash
npm install
```

여기서 Git을 예의주시한 사용자는 `package-lock.json` 파일에도 변화가 발생한 것을 확인하였을 것이다. 해당 JSON 파일은 패키지 버전을 제어하는데 사용되며, 각 버전에 사용된 기호들은 다음을 의미한다.

* `0.13.0`: 반드시 버전 `0.13.0`만을 사용한다.
* `^0.13.0`: 버전 `0.13.0` 이상을 사용한다.
* `~0.13.0`: 버전 `0.13.0` 이상, `0.14.0` 미만을 사용한다.

이는 패키지 간의 호환성에 있어서 매우 중요한 제어요소이다. Gatsby와 유사한 웹사이트 생성 프레임워크인 [Jekyll](https://gko95.github.io/blog/ko.configuring-jekyll-site/#gemfile-파일)과 비교하면 각각 `Gemfile` 및 `Gemfile.lock`와 동일한 역할을 수행한다.
