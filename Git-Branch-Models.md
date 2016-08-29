#Intoduction
이 문서는 프로젝트의 브렌치 모델에 및 관리 전략에 대해 설명합니다.

# Branch Model
## master
테스트가 완료된 안정적인 코드를 저장하는 브렌치 이다.
`develop` 브렌치에서 매 `milestone`마다 `merge`한다.
`develop` 에서 `merge`시 해당 `milestone` 번호를 `tag`로 지정한다.

## develop
개발자들이 바라보는 브렌치 이다.
모든 개발과 QnA는 이곳에서 진행한다.

## topic
`topic` 브렌치는 `develop` 브렌치에서 분기되며, 기능개발을 위한 브렌치이다.
개발자는 이슈 트래커에 등록된 개발 이슈마다, topic 브렌치를 생성하고, 완료시 `develop`브렌치로 `merge`한다.
`topic` 브렌치 에시 feature/gui

#Code Review 
`topic` 브렌치에서 `develop`브렌치로 `merge`하기 위해서는 반드시 `pull request`를 통해 `Code Review`를 진행하여야 한다.
`Code Review`는 프로젝트의 모든사람이 참가하여 진행하고, 모두 합의하면 팀장에 의해 `develop` 브렌치에 `merge`된다.