매주 토요일마다 멘토 [Jongfeel](https://github.com/jongfeel/Software)님의 주최하의 [online 모각코](https://github.com/ThinkAboutSoftware/OnlineSelfCodingGroup)를 진행하고 있는데 [3rd 모각코](https://github.com/ThinkAboutSoftware/OnlineSelfCodingGroup/issues/5)에서 [yoonucho](https://github.com/yoonucho)의 코멘트를 보고 Gatsby에 관심이 생겼다. 이 문서는 Gatsby에 대해 정리하기 위한 문서이다.
# Gatsby.js 란
Gatsby.js는 React 기반의 정적 페이지 생성 프레임워크이다. 여러 가지 특징이 있지만 대표적으로는 여러 가지 데이터를 GraphQL이 관리하도록 가져오고, 그 데이터를 HTML, CSS, React의 Component에 뿌려주는 것이다. 즉 가공할 정보를 GraphQL 에서 가져와서 빌드 시점에 정적 페이지를 만들어 내는 방식을 취하고 있는 것이다. 
# Gatsby Project 구조

### /.cache
Gatsby의 내부 캐시
### /Public
Gatsby build의 Output이 들어간다.
### /src

- /pages
  - 파일 이름과 폴더 이름을 경로로 따르는 페이지
- /component
  - 컴포넌트의 모음 폴더
- /images
  - 이미지 모음 폴더
- /static
  - static 폴더에 파일을 저장하면 Webpack에서 파일을 처리하지 않고 공용 폴더에 복사되는 폴더가 존재한다.

# 설정파일 살펴보기
## gatsby-config.js
Gatsby 사이트의 기본 구성 파일이다.
여기서 사이트 제목 및 설명, 포함 할 Gatsby 플러그인 등 사이트 (메타 데이터)에 대한 정보를 지정할 수 있다.
## gatsby-browser.js
Gatsby 브라우저 API 의 사용이 있는 경우 사용한다.
## gatsby-node.js
Gatsby 노드 API 사용이 있을 경우의 사용법을 정의한다.
## gatsby-ssr.js
Gatsby 서버 사이드 렌더링 API 사용이 있을 경우의 사용법 정의한다.
___
Gatsby는 React를 사용하여 SPA 페이지를 쉽게 구현할 수 있게 해준다.
# SPA(Single Page Application) 란
단일 페이지 어플리케이션(SPA)는 현재 웹개발의 트랜드이다.

기존 웹 서비스는 요청시마다 서버로부터 리소스들과 데이터를 해석하고 화면에 렌더링하는 방식이다. 즉, 로그인이나 어떤 버튼을 누르면 창이 새로고침되는 것을 말한다. 데이터가 달라지면 창 전체를 새로 로드하는 방식!

하지만 SPA는 브라우저에 최초에 한 번 페이지 전체를 로드하고, 이후부터는 특정 부분만 데이터를 reload 하는 것이다.

![image](https://user-images.githubusercontent.com/48875566/107478701-4412b600-6bbd-11eb-9d6e-66902dc18661.png)

# Gatsby 로 블로그 만들기
## Gatsby & Markdown

블로그를 만들때 Post 내용을 Markdown 으로 작성해 두면, 많은 곳에서 재사용하기 쉽다. Gatsby가 Markdown 파일을 읽기 위해서는 몇가지 세팅이 필요하다. Gatsby가 Markdown 파일을 읽어서 정적 HTML 파일로 만드는 방법은 아래 순서대로 이루어진다.

1. `gatsby-source-filesystem` 로 마크다운 파일을 읽는다.
2. `gatsby-transformer-remark` 로 마크다운 파일을 해석한다.
3. 해석된 데이터를 GraphQL로 가져져온다.
4. 가져온 정보를 미리 설정한 템플릿에 배치한다.
5. Gatsby의 createPageAPI를 사용하여 데이터와 템플릿을 정적 페이지 만든다.

### gatsby-config.js 에 필요한 정보 설정하기
Gatsby 로 마크다운을 읽기 위해서는 `gatsby-source-filesystem` 플로그인과 마크다운을 필요한 정보로 해석하기 위한 `gatsby-transformer-remark` 이 필요하다.
해당 내용을 `gatsby-config.js` 에 세팅해야 한다.

```js
// gatsby-config.js
plugins: [
 {
 resolve: `gatsby-source-filesystem`,
 options: {
 name: `markdown-pages`,
 path: `${__dirname}/src/마크다운 파일이 위치할 폴더이름`,
 },
 },
 `gatsby-transformer-remark`,
]
```
### Markdown을 HTML로 변경하기 위한 Template 만들기
- Gatsby는 GraphQL 를 이용해서 Markdown 데이터 정보를 가져온다.
- 가져온 정보는 Template 에게 주어지며, 정의한 곳에 세팅된다.

```js
// markdown-template.js
import React from "react"
import { graphql } from "gatsby"

export default function Template({data}) {
  const { markdownRemark: { frontmatter, html } } = data;
  return (
    <div>
        <h1>{frontmatter.title}</h1>
        <h2>{frontmatter.date}</h2>
        <div
          dangerouslySetInnerHTML={{ __html: html }}
        />
    </div>
  )
}

export const pageQuery = graphql`
  query($path: String!) {
    markdownRemark(frontmatter: { path: { eq: $path } }) {
      html
      frontmatter {
        date(formatString: "YYYY년 MM월 DD일 ")
        path
        title
      }
    }
  }
`
```
### Template을 정적 HTML로 만들기
Gatsby는 Node.js API 으로 정적페이지를 만들어 낸다. 이를 사용하기 위해서는 gatsby-node.js 에 세팅해야 한다. GraphQL 의 allMarkdownRemark 가 읽어온 모든 마크다운을 가져온다. edges에 각각의 node ( markdown ) 정보가 들어 있는데 이 정보와 위해서 작성한 Template 을 합성하여 createPage 에서 실제 정적 파일을 만들어 낸다.

```js
// gatsby-node.js
const path = require("path")

exports.createPages = ({ actions, graphql }) => {
  const { createPage } = actions

  const blogPostTemplate = path.resolve(`템플릿 파일`)

  return graphql(`
    {
      allMarkdownRemark(
        sort: { order: DESC, fields: [frontmatter___date] }
        limit: 1000
      ) {
        edges {
          node {
            frontmatter {
              path
            }
          }
        }
      }
    }
  `).then(result => {
    if (result.errors) {
      return Promise.reject(result.errors)
    }

    result.data.allMarkdownRemark.edges.forEach(({ node }) => {
      createPage({
        path: node.frontmatter.path,
        component: blogPostTemplate,
        context: {},
      })
    })
  })
}
```
### Post 작성
Markdown 을 작성할 때 중요한 점은 GraphQL에게 해당 파일의 정보를 알려줘야 한다는 점이다.
```
---
path: "url 정보"
date: "생성 일자"
title: "타이틀 정보"
---
```


# Reference
- [Gatsby.JS와의 만남 #1 개념잡기](https://medium.com/@congjang/%EA%B0%9C%EB%B0%9C-%EB%AA%A8%EB%A5%B4%EB%8A%94-%EB%94%94%EC%9E%90%EC%9D%B4%EB%84%88-gatsbyjs-%EC%82%AC%EC%9D%B4%ED%8A%B8-%EC%A0%9C%EC%9E%91-%EB%8F%84%EC%A0%84%EA%B8%B0-1-1d557b4155d9)
- [Gatsby 로 Blog 만들기](https://pks2974.medium.com/gatsby-%EB%A1%9C-blog-%EB%A7%8C%EB%93%A4%EA%B8%B0-ac3eed48e068)
- [[WEB] SPA 란?](https://linked2ev.github.io/devlog/2018/08/01/WEB-What-is-SPA/)